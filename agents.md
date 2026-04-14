# agents.md

## Purpose
This file provides guidance for Codex agents to analyze this repository and create documentation helpful for making future changes.

---


## Goal
-  Answer the questions below

---

## Context
- this file is in the project root ib-gateway-docker; all sub-directories and files are relevant context and should be used to answer the questions
- there is a virtual environment in ./envs in the project root. use the python interpreter and
pip in that environment. You can activate it by running this cmd in the root project dir: conda activate ./envs

---


## Constraints
- answers to those questions should be organized by topic into separate topic_name.md files, where "topic_name" is the name of the topic
- if you're unsure of a particular question or the question lacks some detail or specificity, you must ask for clarification instead of asserting what you think is correct
- include supporting citations with your answers to questions

---


## Done When
- All questions have been answered:
- Questions:
1. It looks like latest/ and stable/ correspond to the most recent latest and stable builds of this project, and image-files/ contains the config files and run scripts.
2. I'm not familiar with the X11 virtual framebuffer. What is this? What is it doing?
3. In the Research_FAQ, what is meant by TWS or IB Gateway sockets being "optionally relayed by socat"? What is the purpose?
4. Clarify distinction between the client portal web api and the tws api. Understanding: you can have client code go through TWS API (using TWS or IB Gateway), or you could have client code hit the HTTPS REST endpoints in client portal web api. In the TWS API you're communicating with a TCP socket that IB Gateway or TWS are listening on. This is happening locally, at least as recommended in this project's docs. The client portal web api, your client is making HTTPS calls.
5. What are forward and reverse tunnels and bastions?
6. I see jts.ini.tmpl is the template (contains placeholders such as ${TIME_ZONE}). jts.ini is the concrete default file (already rendered with Etc/UTC in this repo copy). What type of config files are these?
7. What are Docker secrets? Why use it instead of "plain env"?

---


## Guidance for Codex
- 

---

## Output Example
