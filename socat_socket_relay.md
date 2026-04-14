# Socat Socket Relay

## Question

In the Research FAQ, what is meant by TWS or IB Gateway sockets being "optionally relayed by socat"? What is the purpose?

## Answer

It means the real IB API socket still lives on the loopback interface inside the container, and `socat` opens a second listening socket that forwards traffic to it.

The point is compatibility and reachability:

- IB Gateway/TWS keeps its API listener on `127.0.0.1` inside the container.
- `socat` republishes that listener on `0.0.0.0` inside the container on a different port.
- Docker then maps that published container port back to the host’s usual IB API port numbers.

So `socat` is acting as a small TCP relay or shim. It does not change the API protocol; it only makes a localhost-only service reachable from outside the process, and optionally outside the container. If `SSH_TUNNEL=yes`, the repo can skip `socat` and rely on SSH tunneling instead; if `SSH_TUNNEL=both`, it starts both.

## Evidence

- The FAQ says the TWS API socket is local and “optionally relayed by socat in this project”: [RESEARCH_FAQ.md](/Users/arthurvargas/dev/ib-gateway-docker/RESEARCH_FAQ.md#L7)
- The README says `socat` accepts TCP connections from non-localhost and relays them to IB Gateway on localhost because IB Gateway restricts connections to `127.0.0.1` by default: [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L22)
- The ports section explains the exact mapping, for example `127.0.0.1:4001/4002` to container `0.0.0.0:4003/4004`: [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L233), [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L245)
- The relay command is literally `socat TCP-LISTEN:\"${PUBLISHED_PORT}\",fork TCP:127.0.0.1:\"${LOCAL_PORT}\"`: [image-files/scripts/run_socat.sh](/Users/arthurvargas/dev/ib-gateway-docker/image-files/scripts/run_socat.sh#L9)
- The common startup logic starts `socat`, or starts SSH instead, or both depending on `SSH_TUNNEL`: [image-files/scripts/common.sh](/Users/arthurvargas/dev/ib-gateway-docker/image-files/scripts/common.sh#L151)
