# Decisions taken

## Architecture
We are going for a distributed set of production hubs (senders).

![Integrated peer to peer](http://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/metno/MMS/master/architecture/integratedP2P.pu)

This implies that all production hubs need to run their own webservice providing /status,/healthz and /info or /metadata together with an endpoint for the message source. The reasoning is that this will lead to a more robust and simpler system and it is easier to convert to a centralized one later if needed than it would be to convert a centralized one to a distributed one.

![Sentral messaging server](http://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/metno/MMS/master/architecture/sentralServer.pu)

Sketch of centralized architecture

## Command line framework
We pick urfave/cli as a framework due to simpler design. If needed we can switch to spf13/cobra when we see the need, there are some good arguments for using it:
https://www.reddit.com/r/golang/comments/5sdvoh/what_is_the_essential_difference_between/