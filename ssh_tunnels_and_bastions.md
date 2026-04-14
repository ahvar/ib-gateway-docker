# SSH Tunnels And Bastions

## Question

What are forward and reverse tunnels and bastions?

## Answer

A **bastion** is the SSH server that both sides connect through. In this repo’s example, it is the hardened jump host that is reachable from the outside world, while the IB API port itself is not directly exposed.

A **forward tunnel** is an SSH client opening a local listening port and forwarding traffic through SSH to some remote destination. The README’s example uses `ssh -L`, which makes a local port on the client side behave like a path to the remote service.

A **reverse tunnel** is the opposite direction: an SSH client asks the remote SSH server to open a listening port there and send incoming traffic back through the SSH connection. The README’s example uses `ssh -R`, which is how the IB Gateway container exposes its local API port on the bastion.

In this project’s recommended pattern:

1. The container opens a reverse tunnel from the container to the bastion.
2. A client such as Jupyter opens a forward tunnel from its side to that same bastion port.
3. The bastion becomes the rendezvous point, and only SSH needs to be public.

## Evidence

- The README says the container does not run `sshd`; it creates a remote tunnel using the SSH client and exposes the IB Gateway port there: [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L420)
- The README names the bastion explicitly and explains that IB Gateway opens a remote port there while `jupyter-quant` opens a local port tunneled into that same bastion port: [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L428)
- The sample commands show `ssh -NR 4001:localhost:4001 ...` for the reverse tunnel and `ssh -fNL 4001:localhost:4001 ...` for the forward tunnel: [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L443)
- The FAQ summarizes the same pattern as reverse tunnel from the container plus forward tunnel from the client: [RESEARCH_FAQ.md](/Users/arthurvargas/dev/ib-gateway-docker/RESEARCH_FAQ.md#L33)
