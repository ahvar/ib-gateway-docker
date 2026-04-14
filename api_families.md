# API Families

## Question

Clarify distinction between the client portal web api and the tws api.

## Answer

Your understanding is right.

- The **TWS API** is the socket-based API used through TWS or IB Gateway. Your client talks to a long-lived TCP socket, usually on local ports like `4001/4002` for IB Gateway or `7496/7497` for TWS. In this repo that socket may stay localhost-only, or be republished by `socat`, or be carried through an SSH tunnel.
- The **Client Portal Web API** is a separate API family. Your client talks to HTTPS REST endpoints and, for some flows, websocket endpoints exposed by Client Portal Gateway.

So the distinction is not just “different transport for the same thing”; it is two different integration stacks:

- TWS API: socket protocol, event-driven callbacks, IB Gateway/TWS process in the middle.
- Client Portal Web API: HTTP request/response plus websocket streaming, Client Portal Gateway in the middle.

## Evidence

- The FAQ explicitly splits Interactive Brokers APIs into “two different API families”: [RESEARCH_FAQ.md](/Users/arthurvargas/dev/ib-gateway-docker/RESEARCH_FAQ.md#L3)
- For TWS API, it describes a proprietary protocol over a long-lived TCP socket and lists the usual local ports for gateway and TWS: [RESEARCH_FAQ.md](/Users/arthurvargas/dev/ib-gateway-docker/RESEARCH_FAQ.md#L7)
- For Client Portal Web API, it describes HTTPS REST plus websocket endpoints exposed by Client Portal Gateway: [RESEARCH_FAQ.md](/Users/arthurvargas/dev/ib-gateway-docker/RESEARCH_FAQ.md#L13)
- The README’s ports section shows this repo is wiring up the TWS API socket ports, not HTTPS endpoints: [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L231)
