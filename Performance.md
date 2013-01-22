Below are a list of tests which will give you a rough idea of what to expect from Tribe.
All tests are run on my development system (Macbook Air, 1.8Ghz dual core Intel i7, 4GB RAM, OSX 10.8.2) unless otherwise noted.

## Messages per second

This test creates one million named actors and passes an integer through each of them.
Each actor increments the integer before passing it to the next actor.  Note that this test won't use more than a few cores since only a couple actors are busy at any given time.

    class MyActor < Tribe::Actor
      private
      def initialize(options = {})
        super
      end

      def process_event(event)
        case event.command
        when :my_custom
          my_custom_handler(event)
        end
      end

      def my_custom_handler(event)
        if event.data == 999999
          puts "Finished! #{1000000.to_f / (Time.now.utc.to_i - $start_time.to_i)}/s"
        else
          puts event.data if event.data % 10000 == 0
          Tribe.registry["actor_#{event.data}"].enqueue(:my_custom, event.data + 1)
        end
      end

      def exception_handler(e)
        puts concat_e("MyActor (#{identifier}) died.", e)
      end

      def shutdown_handler(event)
        puts "MyActor (#{identifier}) is shutting down.  Put cleanup code here."
      end
    end

    1000000.times do |i|
      MyActor.new(:name => "actor_#{i}")
    end

    $start_time = Time.now.utc
    Tribe.registry['actor_0'].enqueue(:my_custom, 0)

### Results

- MRI Ruby 1.9.3p362: 18,518 messages/sec
- Jruby 1.7.2 with Java 1.7.0_11: 29,411 messages/sec

### Tuning

- MRI Ruby: none
- JRuby: JRUBY_OPTS="-J-Xmn512m -J-Xms2048m -J-Xmx2048m -J-server"

### Conclusion

JRuby provided a substantial performance boost over MRI Ruby.
It is recommended that you use Tribe with JRuby 1.7 and Java 1.7 if possible due to its increased thread and garbage collector performance.