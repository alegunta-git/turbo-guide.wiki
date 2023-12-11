**System Design**
* [System Design prep res](https://blog.pragmaticengineer.com/preparing-for-the-systems-design-and-coding-interviews/)
* [Donne Martin](https://github.com/donnemartin/system-design-primer)
* [t10 sysdesign](https://hackernoon.com/top-10-system-design-interview-questions-for-software-engineers-8561290f0444)

**Scalability**
* [High Scalability](http://highscalability.com/all-time-favorites/)
* [DP Distributed systems](https://www.freecodecamp.org/news/design-patterns-for-distributed-systems/)
* [Software Engineering for Internet Applications](https://philip.greenspun.com/seia/)

**SD White Papers**
* Software Abstractions MIT Press Daniel Jackson
* [G Mapreduce](https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf)
* [G BigTable](https://static.googleusercontent.com/media/research.google.com/en//archive/bigtable-osdi06.pdf) 
* [G ProtocolBuffers](https://spline.de/talks/protobuf.pdf) 
* [G sawzall](https://static.googleusercontent.com/media/research.google.com/en//archive/sawzall-sciprog.pdf)
* [FB Thrift](https://www.ijedr.org/papers/IJEDR2102030.pdf)
* [FB Hive](https://web.cse.ohio-state.edu/~zhang.574/Hive-ICDE10.pdf)
* [FB Tao](https://www.usenix.org/system/files/conference/atc13/atc13-bronson.pdf)
* Quora : Webnode , Livenode



## System Design
* **Functional**
> * Security (OAuth , Encryption)
> * Load Balancing / Proxies / Reverse Proxy
> * Databases : SQL(relational),NOSQL , In-memory DB , Sharding , Redundancy , Replication , Indexes
> * Data Partitioning ( Consistent hashing)
> * Caching (Caching Strategies , Tools like redis/memcached)
> * Microservices Vs Monoliths
> * Message Queues ( MB Kafka , RabbitMQ for async processing)
> * API Design 
> * Rate Limiting ( Throttling users and services , preventing DDOS)
> * Monitoring and Logging (System Health , Metrics , Alerting)
> * Connecting Protocols ( TCP , UDP , HTTPS , Websockets)

* **Non-Functional**
> * Scalability
> * Consistency vs Availability (CAP theorem)
> * Concurrency ( Concurrent Processing , Multithreading , Synchronization)
> * Reliability ( Data replication , Single Point of Failure , System Failover) 
> * Cost Optimization

* **User Facing Products**
> * Social Media Platforms ( Twitter , FB , Instagram , Post updates , Follow users , Timeline generation , Twitter search)
> * URL Shortener ( Bitly , Generating short URLs, Handling redirects ,Analytics)
> * Video Streaming Service ( Netflix/Amazon prime/Hotstar, Video uploads , video Views , Live Streaming , Recommendation Engine)
> * E-commerce Website ( Amazon/Flipkart , Product Search , User Authentication , Online Payment processing , Flash Sale)
> * Web Crawler ( URL Queue Management , HTML parsing , Data Storage)
> * Search Engine( Crawling , Indexing , Query Serving)
> * Chat Application(WA/FB Messenger , Real time messaging , Online indicators , Group Chats) 
> * Ride sharing Service ( Ola/Uber , Ride matching , Tracking , Fare estimation)
> * Gaming Platforms ( Handling multiple players , Real time updates , game state management) 
> * Email Service ( Sending Emails , Receiving emails , Storage of emails , searching emails )
> * Reservation / booking system ( Reliability)
> * Designing Pastebin 
> * Designing Typeahead Suggestion 
> * Designing Facebook’s Newsfeed 
> * Designing Yelp or Nearby Friends 

* **Technical products**
> * Distributed File Storage Service ( S3/Dropbox , Data Sharding , Replication , Fault Tolerance)
> * Rate Limiter
> * Job Scheduler ( Prioritize and distribute jobs to workers)
> * Real-time Analytics Dashboard ( Collection of data , Process data , Data Visualization) 
> * Logging Service ( High throughput , Low latency , Easily Searchable)