Below are a list of tests which will give you a rough idea of what to expect from Tribe.
All tests are run on my development system (Macbook Air, 1.8Ghz dual core Intel i7, 4GB RAM, OSX 10.9.2).

### Message Throughput

This test creates 100,000 actors, 20 counter objects, and increments each counter to 100,000.
All 20 counters are incremented in parallel by passing the counter object between randomly selected actors.
The goal is to maximize the use of multi-core systems.

    require 'tribe/benchmark'
    Tribe::Benchmark::Throughput.run

#### Results

Each benchmark was run 3 times:

- MRI Ruby 2.1.1: (29525, 29271, 29816) = 29,537 messages/second (average)
- Jruby 1.7.11 with Java 1.7.0_51: (95002, 96427, 96539) = 95,989 messages/second (average)

#### Tuning

- MRI Ruby: none
- JRuby: JRUBY_OPTS="-J-Xmn512m -J-Xms2048m -J-Xmx2048m -J-server"

*Note*: The first run with each version of Ruby was excluded in order to give the VM a chance to warm up.
This had no noticable benefit for MRI, but it did have a large benefit for JRuby.

#### Conclusion

JRuby provided a substantial performance boost over MRI Ruby.
It is recommended that you use Tribe with JRuby 1.7 and Java 7 due to its increased thread and garbage collector performance.  Also based on past benchmarks, Ruby 2.1.1 performs substantially better than older versions of MRI (even 2.0).  Most likely this is due to the much improved garbage collector.