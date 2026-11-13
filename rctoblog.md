## 2026

**The invisible engineering behind Lambda’s network \| All Things Distributed**

"When you’re running a single application on a single machine, the topology is trivial. But when you’re running millions of lightweight virtual machines on shared hardware, each needing its own isolated network path, its own security boundaries, and the ability to connect to a customer’s private network, the topology becomes one of the most consequential design decisions that you make. Every device you add, every rule you create, every tunnel you establish has a cost in latency, CPU, and memory. And those costs multiply with density. Get the topology right and builders just see fast, reliable connectivity."  
[https\://www\.allthingsdistributed.com/2026/04/the-invisible-engineering-behind-lambdas-network.html\#:\~:text=When%20you%E2%80%99re%20running,fast%2C%20reliable%20connectivity](https://www.allthingsdistributed.com/2026/04/the-invisible-engineering-behind-lambdas-network.html#:~:text=When%20you%E2%80%99re%20running,fast%2C%20reliable%20connectivity).

**S3 Files and the changing face of S3 \| All Things Distributed**

"Not out of the woods

Deciding on this stage and commit thing was one of those design decisions that provided some boundaries and separation of concerns. It gave us a clear structure, but it didn’t make the hard problems go away. The team still had to navigate real tradeoffs between file and object semantics, performance, and consistency. Let me walk through a few examples to show how nuanced these two abstractions really are, and how the team approached these decisions."  
[https\://www\.allthingsdistributed.com/2026/04/s3-files-and-the-changing-face-of-s3.html\#:\~:text=Not%20out%20of,approached%20these%20decisions](https://www.allthingsdistributed.com/2026/04/s3-files-and-the-changing-face-of-s3.html#:~:text=Not%20out%20of,approached%20these%20decisions).

**A chat with Byron Cook on automated reasoning and trust in AI systems \| All Things Distributed**

"There’s a quote that inspires me on this topic, from Christopher Strachey:

“It has long been my personal view that the separation of practical and theoretical work is artificial and injurious. Much of the practical work done in computing, both in software and in hardware design, is unsound and clumsy because the people who do it have not any clear understanding of the fundamental design principles of their work. Most of the abstract mathematical and theoretical work is sterile because it has no point of contact with real computing.”

In my experience, the best theoretical work is performed when under pressure from real-life challenges and events, including the invention of the digital computer itself. Amazon does a great job of cultivating this environment, giving us just enough pressure that we stay out of our comfort zone, but giving us enough space to go deep and innovate."  
[https\://www\.allthingsdistributed.com/2026/02/a-chat-with-byron-cook-on-automated-reasoning-and-trust-in-ai-systems.html\#:\~:text=There%E2%80%99s%20a%20quote,deep%20and%20innovate](https://www.allthingsdistributed.com/2026/02/a-chat-with-byron-cook-on-automated-reasoning-and-trust-in-ai-systems.html#:~:text=There%E2%80%99s%20a%20quote,deep%20and%20innovate).

**Now Go Build CTO Fellowship: Season 2 \| All Things Distributed**

"What makes this group unique are their journeys to become builders. A lawyer who understands the refugee experience. An international relations graduate who knows reproductive health policy. A student from Mali who saw firsthand what the education system in his country was failing to provide. And rather than waiting for technologists to show up and solve their problems, they picked up the tools themselves and got to work. It’s a scrappiness I’ve seen in the best builders I’ve worked with over two decades at Amazon, and the Fellowship exists to help them go further, faster."  
[https\://www\.allthingsdistributed.com/2026/07/now-go-build-cto-fellowship-season-2.html\#:\~:text=What%20makes%20this,go%20further%2C%20faster](https://www.allthingsdistributed.com/2026/07/now-go-build-cto-fellowship-season-2.html#:~:text=What%20makes%20this,go%20further%2C%20faster).

**On building scalable control planes \| All Things Distributed**

"When I look at the broader industry today, I see echoes of that same pressure playing out at a scale I did not expect, because the arrival of agentic coding has driven the cost of writing software down to almost nothing, and that pushes the hard part of the work somewhere else. When code is cheap, the bottleneck moves to judgment, to figuring out what to build, how to ship it safely, and how to anticipate what your customers will need before they ask. That is the same shift a good control plane makes for the people who build on it, taking the invisible work of keeping infrastructure alive off their plate so they can spend their attention on their customers, only now it is happening to software development as a whole, and even a single-person team feels the need to scale out.

I am not going to pretend I know what building software will look like a year from now, because we are in the middle of a remodel and the walls are still open. What I do know is that it is much easier to move fast when you are standing on a foundation that will not crack under you, and that the problems worth spending a career on have always been the ones that need your judgment rather than your ability to keep the bookkeeping layer from falling over. My hope is that DSQL gives the next generation of builders that foundation, and gives them back the time to go look around corners for their customers, which is the part I always wished we had more room for at EC2.

And as Werner says: “Now, go build.”"  
[https\://www\.allthingsdistributed.com/2026/08/on-building-scalable-control-planes.html\#:\~:text=When%20I%20look,Now%2C%20go%20build.%E2%80%9D](https://www.allthingsdistributed.com/2026/08/on-building-scalable-control-planes.html#:~:text=When%20I%20look,Now%2C%20go%20build.%E2%80%9D)

**On building scalable control planes \| All Things Distributed**

"Taking off the rose-tinted glasses  
If you’re still with me, you’re probably thinking to yourself: “what’s the catch?”

As a relatively new service, there are features that we just don’t support yet. Some of these are gaps that we’re actively filling. Others are more nuanced, and we want to take our time to make sure we build the right thing. A good example is foreign key constraints. Foreign key constraints are a classic database feature that can be very useful and aren’t fundamentally hard to implement. However, foreign keys can also be dangerous at scale. We want to get this right, and that takes time.

One of the advantages of running Postgres on a single node is that it maintains the working set in memory, and cached reads are insanely fast. Real architectures are more complicated though. For example, a control plane using Postgres would run across multiple availability zones and put a connection multiplexing proxy in front of the database. These are necessary steps for availability and scale, but they increase latency. When you build on DSQL, you don’t need to manage these things yourself. You get good (though not quite single-node Postgres good) latency that remains consistent as your application scales. This is exactly what I want as a control plane builder. Yes, I want fast, but I care even more about predictable latency as my application scales."  
[https\://www\.allthingsdistributed.com/2026/08/on-building-scalable-control-planes.html\#:\~:text=Taking%20off%20the,my%20application%20scales](https://www.allthingsdistributed.com/2026/08/on-building-scalable-control-planes.html#:~:text=Taking%20off%20the,my%20application%20scales).

**On building scalable control planes \| All Things Distributed**

"My first job at EC2 was health-checking the fleet, pinging every server and trying to figure out if it was healthy or not, and what I found was the opposite of magic. Things were failing constantly. Hosts were going down, hardware misbehaving, disks dying. I had seen the underbelly of EC2 and it was chaotic. My mental model had gone from “servers are precious things you protect” to “everything is on fire all the time.”

It took a while to shake that feeling, but what I would eventually come to realize was that these failures were tiny drops in an enormous ocean of things working fine. The system was just operating at a scale where failures were a constant, a statistical certainty rather than an emergency. And the thing that made it possible to run a service at that scale without a human responding to every failure, the thing keeping everything humming, was the control plane.

One way or another, my years at AWS have been spent working on control planes. Every AWS service has one, and I like to think of them as our unsung heroes. The better they work, the less anyone notices them. They’re the reason you don’t have to name your servers, and the reason that when hardware fails, you as a customer never have to deal with it. I’ve gotten to build control planes for two major AWS services: EC2, and DSQL. They’re nearly a decade apart, yet the hard lessons from building one led directly to the design of the other, and that’s the story I want to tell today.

What is a contro"  
[https\://www\.allthingsdistributed.com/2026/08/on-building-scalable-control-planes.html\#:\~:text=My%20first%20job,is%20a%20control](https://www.allthingsdistributed.com/2026/08/on-building-scalable-control-planes.html#:~:text=My%20first%20job,is%20a%20control)

**DuckDB and the changing physics of analytics \| All Things Distributed**

"One place where the physics have changed an awful lot and have wildly influenced system design is in data processing. Processing data, especially for reasonably sophisticated queries, turns into a very complicated systems problem very quickly. There’s a direct tension between the complexity of the query and the scale of the data being processed, which is that data dependencies between data in different parts of a data set make parallelization difficult and inefficient because you need more and more fast memory to work across those dependent bits of data, and parallelization, either because of distribution or concurrency control, inevitably means doing stuff that complicates and slows down that memory. For this reason, processing tasks are always easiest and most efficient to deal with on a single, fast computer, BUT, the volume of data that we deal with just keeps growing and growing. And so, when we need to process really big data sets and the constrained resource (the physics of the day) is our ability to read it fast enough – where the NIC or the disk on a single server just can’t even make it through the volume of data we want to process in, say, a single day — we tend to reach for distributed processing tools. We find ways to partition the processing task, we spread it out across a lot of parallel servers, we do as much as we can in partitioned parallel execution, and then we combine the results (hopefully as a much more compact set of intermediate data with a lot less work required) into a single answer."  
[https\://www\.allthingsdistributed.com/2026/08/duckdb-and-the-changing-physics-of-analytics.html\#:\~:text=One%20place%20where,a%20single%20answer](https://www.allthingsdistributed.com/2026/08/duckdb-and-the-changing-physics-of-analytics.html#:~:text=One%20place%20where,a%20single%20answer).


## 2025

https://www.allthingsdistributed.com/2025/05/just-make-it-scale-an-aurora-dsql-story.html

But after a few weeks, it compiled and the results surprised us. The code was 10x faster than our carefully tuned Kotlin implementation – despite no attempt to make it faster. To put this in perspective, we had spent years incrementally improving the Kotlin version from 2,000 to 3,000 transactions per second (TPS). The Rust version, written by Java developers who were new to the language, clocked 30,000 TPS.

This was one of those moments that fundamentally shifts your thinking. Suddenly, the couple of weeks spent learning Rust no longer looked like a big deal, when compared with how long it’d have taken us to get the same results on the JVM. We stopped asking, “Should we be using Rust?” and started asking “Where else could Rust help us solve our problems?

https://www.allthingsdistributed.com/2025/11/tech-predictions-for-2026-and-beyond.html

Time and time again we have seen that lowering the barrier for entry doesn’t eliminate the need for human expertise, it amplifies it. Generative AI lets us generate code in seconds, but if you put garbage in, you get really convincing garbage out. The AI doesn’t sit in budget meetings where leadership debates whether to optimize for cost or performance. It doesn’t understand that the customer service system needs five 9s of uptime while the internal reporting dashboard can go down during peak sales periods. It can’t read between the lines when a stakeholder says, “make it fast” but might mean “make it cheap.” The politics, the constraints, the unspoken priorities that shape every technical decision are nuanced and require a developer who understands why it matters to the humans who pay for it and the humans that will use it.

https://www.allthingsdistributed.com/2025/11/tech-predictions-for-2026-and-beyond.html#:~:text=Time%20and%20time,will%20use%20it.

https://www.allthingsdistributed.com/2025/05/just-make-it-scale-an-aurora-dsql-story.html

https://www.allthingsdistributed.com/2025/08/removing-friction-from-sage-maker-development.html

https://www.allthingsdistributed.com/2025/10/better-with-age.html

https://www.allthingsdistributed.com/2025/10/what-is-ussd-and-who-cares.html

Not everything needs to be engineered to the level of Apollo 11’s guidance computer. Sure, it’s a pinnacle of constraints-driven design using a measly 4KB of RAM to get astronauts to the moon and back safely. But that’s bespoke engineering for an extraordinary mission. The best engineering blends into the background of everyday life. You don’t think about driving your car or paying for groceries. No one writes headlines when someone sends money from Lagos to Kigali or uploads a file to S3. When technology works so well that it’s practically invisible—that’s probably the best compliment you can get.

As builders, it’s our job to abstract away the complex, to find elegant solutions for hard problems. And when we get it right, it can be a beautiful thing. But we need to avoid the temptation to engineer for the sake of engineering, and to always work backward from the needs of our customer.

That’s why what’s happening in Sub-Saharan Africa isn’t just impressive in a regional context, it’s a blueprint to build more resilient, efficient, cost-aware systems anywhere in the world.

## 2024

[imp faq example]
https://www.allthingsdistributed.com/2024/11/aws-lambda-turns-10-a-rare-look-at-the-doc-that-started-it.html

As an Amazonian, regardless of role or seniority, there is an expectation that when you have a good idea, you’ll put pen to paper and craft a compelling narrative. These docs take many forms: one-pagers, two-pagers, the infamous six-pager, and of course PR/FAQs – a press release followed by frequently asked questions we anticipate our customers will have, or that our internal stakeholders will (and often do) have. These press releases are internal tools, not shared broadly, designed to ensure we clearly define what we will deliver for customers. And while each of these docs has a different purpose, the rationale remains the same. Writing forces the author to be clear, precise, and detailed. To string sentences together, take a position, and support that position with data. It places the burden on the author to avoid anything confusing or that could be misinterpreted by the reader. It’s hard work. I’ve never seen someone get it right the first time. It takes collecting feedback and revising and then revising again. But a good idea backed by a crisp doc has proven it can produce wonderful products – it’s something we’ve seen over-and-over again from 1-click buying and Amazon Prime to the launch of AWS and Kindle. So today, on Lambda’s tenth anniversary, I’d like to share the PR/FAQ that launched one of AWS’s foundational services. It’s been slightly modified for length, repetition, and readability, but it provides a peek behind the curtain at the customer problems we were observing in the early 2010s, and our vision for serverless compute. 

[read this]
https://www.allthingsdistributed.com/2024/08/continuous-reinvention-a-brief-history-of-block-storage-at-aws.html

https://www.allthingsdistributed.com/2024/06/introducing-distill-cli.html#:~:text=A%20few%20weeks,support%20for%20Markdown)

A few weeks ago, I wrote about a project our team has been working on called Distill. A simple application that summarizes and extracts important details from our daily meetings. At the end of that post, I promised you a CLI version written in Rust. After a few code reviews from Rustaceans at Amazon and a bit of polish, today, I’m ready to share the Distill CLI.
After you build from source, simply pass Distill CLI a media file and select the S3 bucket where you’d like to store the file. Today, Distill supports outputting summaries as Word documents, text files, and printing directly to terminal (the default). You’ll find that it’s easily extensible – my team (OCTO) is already using it to export summaries of our team meetings directly to Slack (and working on support for Markdown)

Rust has a reputation for being a difficult language to learn and I won’t dispute that there is a learning curve. It will take time to get familiar with the borrow checker, and you will fight with the compiler. It’s a lot like writing a PRFAQ for a new idea at Amazon. There is a lot of friction up front, which is sometimes hard when all you really want to do is jump into the IDE and start building. But once you’re on the other side, there is tremendous potential to pick up velocity. Remember, the cost to build a system, service, or application is nothing compared to the cost of operating it, so the way you build should be continually under scrutiny. 

If you take nothing else away from this post, I encourage you to actively look for efficiencies in all aspects of your work. Tinker. Measure. Because everything has a cost, and cost is a pretty good proxy for a sustainable system.

Now, go build!

Faced with these problems on a daily basis, my team – a small tiger team I like to call OCTO (Office of the CTO) – saw an opportunity to use AI to augment our team meetings. They have developed a simple, and straightforward proof of concept for ourselves, that uses AWS services like Lambda, Transcribe, and Bedrock to transcribe and summarize our virtual team meetings. It allows us to gather notes from our meetings, but stay focused on the conversation itself, as the granular details of the discussion are automatically captured (it even creates a list of to-dos). And today, we’re open sourcing the tool, which our team calls “Distill”, in the hopes that others might find this useful as well: https://github.com/aws-samples/amazon-bedrock-audio-summarizer. 


https://www.allthingsdistributed.com/2024/05/hacking-our-way-to-better-team-meetings.html#:~:text=The%20app%20itself,our%20S3%20bucket.

The app itself is simple — and this is intentional. I subscribe to the idea that systems should be made as simple as possible, but no simpler. First, we upload an audio file of our meeting to an S3 bucket. Then an S3 trigger notifies a Lambda function, which initiates the transcription process. An Event Bridge rule is used to automatically invoke a second Lambda function when any Transcribe job beginning with summarizer- has a newly updated status of COMPLETED. Once the transcription is complete, this Lambda function takes the transcript and sends it with an instruction prompt to Bedrock to create a summary. In our case, we’re using Claude 3 Sonnet for inference, but you can adapt the code to use any model available to you in Bedrock. When inference is complete, the summary of our meeting — including high-level takeaways and any to-dos — is stored back in our S3 bucket. 

It’s not always about solving the “big” problem in one swoop with technology. Sometimes it’s about chipping away at everyday problems. Finding simple solutions that become the foundation for incremental and meaningful innovation. 

I’m particularly interested in where this goes next. We now live in a world where an AI powered bot can sit on your calls and can act in real time. Taking notes, answering questions, tracking tasks, removing PII, even looking things up that would have otherwise been distracting and slowing down the call while one individual tried to find the data. By sharing our simple app, the intention isn’t to show off “something shiny and new”, it’s to show you that if we can build it, so can you. And I’m curious to see how the open-source community will use it. How they’ll extend it. What they’ll create on top of it. And this is what I find really exciting — the potential for simple AI-based tools to help us in more and more ways. Not as replacements for human ingenuity, but aides that make us better. 

https://www.allthingsdistributed.com/2024/03/district-heating-using-data-centers-to-heat-communities.html#:~:text=And%20just%20as,years%20to%20come

And just as important as the district heating program itself, is the transformation underway in Tallaght. They have welcomed industries like cloud computing, they’re investing in their youth with education programs that run from primary school through university, and the local hospital has embraced machine learning and other cloud technologies to improve outcomes for patients in their community. Like the many components of the network delivering heat, this model of cross-industry collaboration shows that when everyone plays their part, everyone benefits. Give and take, input and output. In a world seeking to balance sustainability with connectivity and consumption, Tallaght is a blueprint for how industry and communities can come together to achieve amazing outcomes. It’s a model I hope to see widely adopted in the years to come 




https://www.allthingsdistributed.com/2024/08/continuous-reinvention-a-brief-history-of-block-storage-at-aws.html#:~:text=When%20I%20was,well%2Ddefined%20APIs.

When I was an undergraduate student, while I loved most of my classes, there were a couple that I had a love-hate relationship with. “Algorithms” was taught at a graduate level at my university for both undergraduates and graduates. I found the coursework intense, but I eventually fell in love with the topic, and Introduction to Algorithms, commonly referred to as CLR, is one of the few textbooks I retained, and still occasionally reference. What I didn’t realize until I joined Amazon, and seems obvious in hindsight, is that you can design an organization much the same way you can design a software system. Different algorithms have different benefits and tradeoffs in how your organization functions. Where practical, Amazon chooses a divide and conquer approach, and keeps teams small and focused on a self-contained component with well-defined APIs. 


During this trip, I met with Aerodyne, a Malaysian-based drone and drone data company that got its start in aerial mapping data and imagery. When devastating floods struck the region in 2014, the company saw an opportunity to use its drone technology for search and rescue. They deployed their drones to map water flows and gather data, which aided in creating evacuation routes and mapping rescue paths. This pivot showed how the company’s innovative technology could create massive positive impact in times of crisis. 

https://www.allthingsdistributed.com/2024/12/tech-predictions-for-2025-and-beyond.html#:~:text=In%20the%20past,misinformation%20and%20disinformation.

https://www.allthingsdistributed.com/2024/12/tech-predictions-for-2025-and-beyond.html#:~:text=diverse%2C%20on%2Dthe,guide%20response%20efforts.

https://www.allthingsdistributed.com/2024/12/tech-predictions-for-2025-and-beyond.html#:~:text=recently%20announced%20the,communication%20systems%20fail


https://www.allthingsdistributed.com/2024/08/empowering-builders-with-new-aws-asia-pacific-malaysia-region.html#:~:text=During%20this%20trip,times%20of%20crisis.


## 2023
## 2022
## 2021
## 2020
## 2019
## 2018
## 2017
## 2016
## 2015
## 2014
## 2013
## 2012
## 2011
## 2010
## 2009
## 2008
## 2007
## 2006



## 2005

**Feeds Redirected**

December 22, 2005 • 143 words

I have redirected the rss & atom feeds at weblogs.cs.cornell.edu to the their new home at http://www.allthingsdistributed.com/. I used a permanent redirect so I am hoping that bloglines and other aggregators will eventually figure out that they should start polling those feeds directly instead of continue to be redirected by the old site.

**The Return & The Move**
A lot of things happened in that past months that were worthwhile writing about. New distributed systems and architectural insights, great conversations, new gadgets, good books, interesting articles and conferences, and some very cool new Amazon.com technologies (e.g. [Mechanical Turk](http://www.mturk.com/) and [the public access to Alexa](http://websearch.alexa.com/welcome.html)). However I thought that it was appropriate to first move the weblog from the Cornell servers to a personal place. That took a while to materialize, but I believe I now have everything in place to execute this move.

**Two Recommended Essayists**
There are two online technology essay writers who I truly enjoy reading: [Scott Berkun](http://www.scottberkun.com/) and [Paul Graham](http://www.paulgraham.com/). Paul is probably the more well known of the two given his [Hacker and Painters](http://www.amazon.com/exec/obidos/tg/detail/-/0596006624/) book, but I think that both have a unique insights in the software industry and the development process. Both are excellent writers who take a deeper, philosophical look at human nature and the specifically the traits of professionals,