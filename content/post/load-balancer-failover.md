+++
title = "What Happens When One Server Dies Mid-Traffic?"
description = "The story of my part in our team’s software load balancer: building backends that fail on purpose, racing our Python proxy against HAProxy, and learning to report the errors as carefully as the wins."
date = 2026-12-04T19:00:00+05:00
showAuthor = false
showTableOfContents = false
showWordCount = false
categories = ["Projects"]
tags = ["Networking", "Load Balancing", "Benchmarking", "HAProxy", "Docker"]
featureimage = "/img/writing/load-balancer-banner.svg"
featureimagealt = "Cover showing a client, a load balancer and three backends, with the middle backend marked down"
articletype = "Project story"
+++

The final demo of our Computer Networks project fits in three lines.

Six requests go out and the three backends answer **2 / 2 / 2**. We stop backend2, and after three failed health checks the next six requests come back **3 / 0 / 3**. We restart it and the counts return to **2 / 2 / 2**.

Getting to those three lines took our team of three about two weeks. This is the story of my part of it.

### Three people, one request path

The project was a software load balancer: a program that receives every request and decides which of several servers should handle it. If one of those servers dies, the load balancer should notice and stop sending it traffic.

We split the work into three parts:

- **Mushaf Ali Mir** wrote the Python proxy: the scheduling algorithms (round robin, least connections and IP hash) and the health checks.
- **Abbas Ahmed** built the network it runs on: Linux namespaces, two routers, addressing and traffic shaping.
- **I** built the backends the proxy sends traffic to, set up HAProxy as a reference, and wrote the tools that measured how the two compared.

That last part came down to one question: *is our proxy any good?* The only honest way I could see to answer it was to race it against something that already is. HAProxy is a production load balancer used by large websites, so it became our yardstick.

### Backends that misbehave on purpose

Three identical, instant backends would make every algorithm look the same. So each of my backends, Nginx in front of a small Python app inside Docker, takes its response delay from an environment variable. In the tests one answers immediately, one waits 100 ms and one waits 500 ms. That gives the algorithms something real to disagree about.

My first attempt went into the repository at 3:20 a.m. as a learning experiment, and I had reverted it by 3:32. The version that stayed was committed that afternoon.

The first real bug was about timing. Nginx can start accepting requests before the Python app behind it is ready, and in that gap it answers with a 502 or 503 error. My failure runner's start-up check took that as the wrong backend answering and aborted the trial. It now treats those errors as "not ready yet" and keeps waiting until every backend answers with its own name and is marked healthy. Only then does the traffic start.

### Reverting my own pull request

On 29 November I reverted my first benchmarking pull request and resubmitted the work that evening as a new one. The second version contained the HAProxy configurations, validation tooling and a written method for running the benchmarks locally, without the GitHub Actions workflows I had included the first time. It was the version the team merged.

### Racing it fairly

A benchmark is an experiment, so I tried to run it like one:

- Python and HAProxy ran in **alternating pairs** against the same backends, so neither always got the "warmer" machine.
- Every condition ran **three times for 60 seconds**, and the charts show the spread between runs, not just the average.
- Each simulated client opened a **fresh connection for every request**, at 50, 200 and 500 clients, for all three algorithms.

HAProxy was faster, which is what you would expect from a mature load balancer written in C. With 500 round-robin clients on one machine, our proxy averaged **1,616 successful requests per second** and HAProxy **2,015**. Neither recorded an error in those runs.

### Pulling the plug

Speed was not the real test. The project was called *with health checks* for a reason. My failure runner stops backend2 while traffic is flowing, restarts it, and records when each load balancer notices.

![Timeline of six trials: backend2 is stopped at 30 seconds, marked down about 2.5 seconds later, restarted at 45 seconds and marked up again under a second after that](/img/writing/load-balancer/failure-timeline.png)

Across three 50-client trials each:

- Our proxy marked the dead backend **down in 2.49 s** on average. HAProxy took **2.37 s**.
- After the restart, ours brought it back **up in 0.57 s**. HAProxy took **0.41 s**.
- HAProxy failed far fewer requests during the outage: **169** across three runs, against our **753**.

That last gap is where our proxy had the most to learn. It noticed failures almost as fast as HAProxy, but more requests failed while it did.

### The errors I had to explain

Getting numbers was only half the job. The other half was not over-reading them.

In one Docker trial HAProxy returned **47 HTTP 503 errors** during an outage. It would have been easy to write that HAProxy sent traffic to a server it knew was dead. The error trace said otherwise: every one of those 47 requests had been accepted *before* HAProxy marked the backend down, and finished after. That is a transition window, not a routing bug, so that is what the report says.

The machine caused problems too. The first full attempt at 500 clients ran out of **file descriptors**: Linux's default limit of 1,024 open files per process was not enough for that many connections. We raised the limit to 65,536, archived the broken run separately and excluded it from the results, instead of quietly mixing it in.

Measuring also turned up things to fix in the proxy itself. I added **upstream timeouts**, so a stalled backend now produces a `504 Gateway Timeout` instead of a hanging request. I also added stricter **HTTP response checks** for `Content-Length` mismatches, chunked encoding, and responses that must not have a body, before the proxy reuses a connection.

### The final run

The last evaluation ran on real Docker containers across Abbas's routed network:

- **81 trials** of our proxy: three algorithms, three client counts, and three network conditions (normal, added delay and limited bandwidth), each repeated three times
- **9 matching HAProxy controls**

In every trial backend2 was stopped at 30 seconds and restarted at 45, and all 90 passed the checks for request counts, routing around the failed backend, and recovery.

For the presentation I also built a small browser viewer. You can pick one request and follow it from the client through the proxy, Nginx and the backend app, and watch the health probes turn a backend down and up again.

The team disclosed in the repository that we used OpenAI Codex for implementation help, debugging, benchmark tooling, visualizations and documentation. The measurements come from recorded runs, and the raw files are published with checksums so anyone can verify them.

### What I learned

- **A benchmark is only as honest as its write-up.** Repeating runs, showing spread and reporting errors matter as much as the headline number.
- **The environment is part of the result.** Container start-up timing and file-descriptor limits shaped our results, not just our code.
- **Comparing against a real tool keeps you humble.** HAProxy set a standard our proxy didn't fully meet, and that told us exactly where to improve.

### Links

[View the repository](https://github.com/RED-Mushaf-Ali-Mir/Software-Load-Balancer-With-Health-Checks) · [Benchmark evidence](https://github.com/RED-Mushaf-Ali-Mir/Software-Load-Balancer-With-Health-Checks/blob/main/docs/benchmark/evidence/README.md) · [Technical report](https://github.com/RED-Mushaf-Ali-Mir/Software-Load-Balancer-With-Health-Checks/blob/main/docs/report/project.pdf)
