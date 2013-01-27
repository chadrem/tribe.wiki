Integrating Tribe actors with Active Record is a simple process.

Make sure Active Record is setup to use connection pooling.  Below is an example for Rails development mode.  Note that you will need to make sure your pool size is large enough.  Tribe defaults to 20 worker threads so the below pool size of 50 is more than enough:

    development:
      adapter: mysql2
      pool: 50
      timeout: 5000
      reconnect: true
      database: my_app_dev
      username: root

Create a mixin (actable.rb) in your project:

    module MyApp
      module Actable
        def process_event(event)
          ActiveRecord::Base.connection_pool.with_connection do
            super
          end
        end
      end
    end

Include the mixin in your custom actor class:

    class MyActor < Tribe::Actor
      include MyApp::Actable

      ...

    end

Your actor will now checkout an Active Record connection for each event that it processes.
The connection will be returned to the pool after the event is processed.
