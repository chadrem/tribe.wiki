Below are a list of tests which will give you a rough idea of what to expect from Tribe.
All tests are run on my development system (Macbook Air, 1.8Ghz dual core Intel i7, 4GB RAM, OSX 10.8.3).

### Message Throughput

This test creates 100,000 actors, 20 counter objects, and increments each counter to 100,000.
All 20 counters are incremented in parallel by passing the counter object between randomly selected actors.
The goal is to maximize the use of multi-core systems.

    require 'tribe/benchmark'
    Tribe::Bechmark::Throughput.run

#### Results

Each benchmark was run 3 times with a fresh IRB session (rake console):

- MRI Ruby 2.0.0p195: (15850, 15852, 16222) = 15,974 messages/second (average)
- Jruby 1.7.4 with Java 1.7.0_13: (81499, 89214, 88589) = 86,434 messages/second (average)

#### Tuning

- MRI Ruby: none
- JRuby: JRUBY_OPTS="-J-Xmn512m -J-Xms2048m -J-Xmx2048m -J-server"

#### Conclusion

JRuby provided a substantial performance boost over MRI Ruby.
It is recommended that you use Tribe with JRuby 1.7 and Java 1.7 due to its increased thread and garbage collector performance.