# Why resource handling is important: infinite explosion bug

In Raft consensus, when a node has not received a heartbeat from a leader
within some set timeframe, it reaches out to other nodes over the network and
asks for their vote. During test runs, it's sufficient to run 3- or 5-node
clusters with reasonable time constraints between heartbeats and election
timeouts. To trigger this bug, I had scaled the cluster to 13 nodes and kept
the timeout more or less the same. While one might assume this would lead to
more elections and possibly instability, it caused an infinite election and an
increase in resource usage.

For this test, the 13-node cluster was run as a single process instead of using
different processes or computers. This helped identify that the bug existed and
made debugging easier.

#### Constraints

These were the constraints used across different runs of the application:

- heartbeat interval: 400ms
- minimum election interval: 1000ms
- maximum election interval: 1300ms
- all nodes were run as a single process

The application was monitored via `pprof` and the race detector, and each run
had a different runtime.

The metrics for identifying resource usage were primarily the number of
goroutines spawned for each run. Later on, I was able to trace this back to the
number of elections a cluster had undergone over time. These routines
represented an RPC connection (new or already existing) in transit, sending or
receiving data, or a live connection held with a peer.

#### Results

| elections_passed | goroutines_spawned | artefacts |
|---|---:|---|
| 1 | 97 | https://github.com/persona-mp3/fsm/blob/main/bugs/resources/rpc-conn-1.txt |
| 3 | 147 | https://github.com/persona-mp3/fsm/blob/main/bugs/resources/rpc-conn-2.txt |
| 9 | 289 | https://github.com/persona-mp3/fsm/blob/main/bugs/resources/rpc-conn-3.txt |

##### Note: From now on, we'll use the first run as a reference. Everything else said still applies to other runs, except where otherwise stated.

For each log, the root cause can be identified by looking at how many other
nodes a single node is currently in contact with over the network. I was able
to get this by looking at `net/rpc.(*Client).input` from within the stack
trace. Since a node has to reach 12 other nodes within the cluster, excluding
itself (during the candidate/election state):
```text
12 @ 0x4c852e 0x487d77 0x4c76e5 0x575f71 0x577af9 0x577acf 0x6536cb 0x667f4d 0x5cbf18 0x535411 0x5de545 0x5de4d8 0x5ebed8 0x5ec57e 0x5ecc45 0x5ec90e 0x96aa0f 0x9693d2 0x4d01c1
#	0x5ebed7	encoding/gob.(*Decoder).recvMessage+0x77		/nix/store/33fw5m31lfcnk4ff2f0df7j2bxnh8lgk-go-1.26.3/share/go/src/encoding/gob/decoder.go:84
#	0x96aa0e	net/rpc.(*gobClientCodec).ReadResponseHeader+0x4e	/nix/store/33fw5m31lfcnk4ff2f0df7j2bxnh8lgk-go-1.26.3/share/go/src/net/rpc/client.go:228
#	0x9693d1	net/rpc.(*Client).input+0x111				/nix/store/33fw5m31lfcnk4ff2f0df7j2bxnh8lgk-go-1.26.3/share/go/src/net/rpc/client.go:109

```

So all node goroutines are blocked on the `net/rpc.(*Client).input` call,
waiting to receive some data from the respective client. We can also infer
that, since each node goroutine is waiting on a reply from a client, other
clients are waiting for their own replies. We can see this in
`net/rpc.(*Server).ServeConn`:

```text
12 @ 0x4c852e 0x487d77 0x4c76e5 0x575f71 0x577af9 0x577acf 0x6536cb 0x667f4d 0x5cbf18 0x535411 0x5de545 0x5de4d8 0x5ebed8 0x5ec57e 0x5ecc45 0x5ec90e 0x96df0f 0x9701cd 0x96fc9c 0x96eec7 0x96ed58 0x4d01c1
#	0x96df0e	net/rpc.(*gobServerCodec).ReadRequestHeader+0x4e	/nix/store/33fw5m31lfcnk4ff2f0df7j2bxnh8lgk-go-1.26.3/share/go/src/net/rpc/server.go:403
#	0x96ed57	net/rpc.(*Server).ServeConn+0x637			/nix/store/33fw5m31lfcnk4ff2f0df7j2bxnh8lgk-go-1.26.3/share/go/src/net/rpc/server.go:455
// some logs have been removed for brevity
```

To make more sense of what was happening, I decided to look at the underlying OS sockets to see if these many connections were even possible, using `lsof` to check how many connections a single node had. In this case, we checked a node serving on port `4002`, and I saw lots of cyclic and idle connections for this node:
```bash
lsof -i :4002 -T qs

COMMAND   PID   USER  FD   TYPE DEVICE SIZE/OFF NODE NAME
fsm     82568 house  36u  IPv4 247183      0t0  TCP localhost:pxc-spvr-ft (LISTEN)
fsm     82568 house  69u  IPv4 245336      0t0  TCP localhost:36688->localhost:pxc-spvr-ft (ESTABLISHED)
fsm     82568 house  72u  IPv4 247206      0t0  TCP localhost:pxc-spvr-ft->localhost:36688 (ESTABLISHED)
fsm     82568 house  99u  IPv4 249045      0t0  TCP localhost:36698->localhost:pxc-spvr-ft (ESTABLISHED)
fsm     82568 house 100u  IPv4 250981      0t0  TCP localhost:pxc-spvr-ft->localhost:36698 (ESTABLISHED)
fsm     82568 house 111u  IPv4 253027      0t0  TCP localhost:mapx->localhost:pxc-spvr-ft (ESTABLISHED)
fsm     82568 house 112u  IPv4 241141      0t0  TCP localhost:pxc-spvr-ft->localhost:mapx (ESTABLISHED)
fsm     82568 house 115u  IPv4 236324      0t0  TCP localhost:36710->localhost:pxc-spvr-ft (ESTABLISHED)
fsm     82568 house 117u  IPv4 240399      0t0  TCP localhost:36710->localhost:pxc-spvr-ft (ESTABLISHED)
fsm     82568 house 139u  IPv4 253035      0t0  TCP localhost:36724->localhost:pxc-spvr-ft (ESTABLISHED)
fsm     82568 house 142u  IPv4 245357      0t0  TCP localhost:pxc-spvr-ft->localhost:36724 (ESTABLISHED)
fsm     82568 house 161u  IPv4 252059      0t0  TCP localhost:36740 (ESTABLISHED)
fsm     82568 house 162u  IPv4 238239      0t0  TCP localhost:36740->localhost:pxc-spvr-ft (ESTABLISHED)

```

### Root Cause

Throughout continuous debugging, I noticed the issue only happened after an
election phase of the cluster. Terms would increase, while the number of
connections and/or goroutines spiked. This helped narrow down at which stage or
phase the spike had occurred.

The root cause was that, after a node lost an election, it left those
connections open. Meanwhile, nodes that had been reached out to, i.e.
`Followers`, did not close their connections with others.

The fix here was to add cleanup code for handling connections after
opening/closing them, specifically at the `Candidate` state.

This was the main code that was added after a node lost an election. If it won,
those connections would be reused by the node in a `Leader` state.

```go
func (n *Node) closeConnections() {
  peers := n.getRPCPeers()
  for _, p := range peers {
    if err := p.Close(); err != nil {
        n.log.Println(err.Error())
     }
  }
}

```


After this fix, the maximum number of goroutines making RPC calls remained at
twelve across different election terms. We forced new election terms by
continuously killing the leader and bringing it back, increasing the number of
nodes and slightly increasing the timeouts. All of this was still run within a
single process.

While this is mainly called to clean up after a failed election process, the
connections are kept alive for Worker routines to send RPCs after the node
transitions to a `Leader`, instead of having to recreate new network
connections. These Workers also have a cleanup function to make sure the
connections are not left open and that the same issue doesn't happen again.

```go
func (w *Worker) Run(
    ctx context.Context, leaderId string, peer *Peer, currentTerm uint64, heartbeat time.Duration,
) {
    ticker := time.NewTicker(heartbeat)
    defer func() {
        ticker.Stop()
        if peer.rpcConn != nil {
            if err := peer.rpcConn.Close(); err != nil {
                w.logger.Error("worker exiting and failed to close connection with peer", "err", err)
            }
        }
        w.logger.Info("worker exiting, closing connection with peer")

    }()

    leaderCommit := w.leaderCommit

... more code
}

```
### Scar

Now, for every file, IO buffer, or some sort of 'resource' opened by my
application, I become a maniac about where and when it's destroyed, closed, who
is managing it, or returned to the OS.

However, a better fix that could have been done earlier on would have been to
ensure that, if the application required keep-alive connections, all nodes
would dial each other once and save that connection instead of repeatedly
creating and destroying connections.

So the current workflow for the application involves a node going from
`Follower` state to `Candidate` state, reaching out to other nodes in the
cluster by creating RPC connections.

If the election is successful, the connections are reserved for the `Leader`,
and the `Leader` hands ownership and management of these connections to the
`Worker` routines. Otherwise, all the connections created are closed.
