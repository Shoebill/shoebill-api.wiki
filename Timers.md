# Timers

Shoebill provides two types for creating timers: [Timer](https://github.com/Shoebill/shoebill-api/blob/c6d144fd088b816519998e3f33b255169229e48d/src/main/java/net/gtaun/shoebill/object/Timer.java) and [TemporaryTimer](https://github.com/Shoebill/shoebill-common/blob/master/src/main/java/net/gtaun/shoebill/common/timers/TemporaryTimer.java)*. The difference between them is that if you do not store a reference to `Timer` instance, it will be destroyed whereas instances of `TemporaryTimer` will only be destroyed after they complete they interval. As the name suggests _Temporary Timers_ should be used for short/temporary tasks where stopping the timer isn't necessary.


\* **Note** To use `TemporaryTimer` you need to add `shoebill-common` as a dependency in your project.


## Timer creating

    // Java
    public class TimerTest extends Plugin {
   
        private Timer minuteTimer;      
        private Timer hourlyTimer;
   
        public onEnable() throws Throwable {
            // 60000 = 60 * 1000 = 1 minute
            this.minuteTimer = Timer.create(60000, 1, (i) -> {
                getLogger().info("A minute has passed");
            });
            this.minuteTimer.start()
 
            this.hourlyTimer = Timer.create(60*60*1000, (i) -> {
                getLogger().info("An another hour has passed");
            });
            this.hourlyTimer.start();
        }

        public onDisable() throws Throwable {
            this.hourlyTimer.stop();
        }
    }
    // Kotlin
    class TimerTest: Plugin() {
        private var minuteTimer: Timer? = null
        private var hourlyTimer: Timer? = null

        override fun onEnable() {
            minuteTimer = Timer.create(60000, 1, { i -> 
                logger.info("A minute has passed")
            })
            minuteTimer?.start()

            hourlyTimer = Timer.create(60*60*1000, { i -> 
                logger.info("An another hour has passed")
            })
            hourlyTimer?.start()
        }

        override fun onDisable() {
            hourlyTimer?.stop()
        }
    }
    
The same result with using `TemporaryTimer`:
 
    // Java
    public class TimerTest extends Plugin {
    
        public onEnable() throws Throwable {
            // 60000 = 60 * 1000 = 1 minute
            TemporaryTimer.create(60000, 1, (i) -> {
                getLogger().info("A minute has passed");
            }).start();
    
    
            TemporaryTimer.create(60*60*1000, (i) -> {
                getLogger().info("An another hour has passed");
            }).start();
        }
    }
    // Kotlin
    class TimerTest: Plugin() {
        override fun onEnable() {
            TemporaryTimer.create(60000, 1, { i -> 
                logger.info("A minute has passed")
            }).start()
    
            TemporaryTimer.create(60*60*1000, { i -> 
                logger.info("An another hour has passed")
            }).start()
        }
    }

Now if there were no instance variables for `minuteTimer`and `hourlyTimer` they would be destroyed without finishing! 

## .create Arguments

|    Name  | Description |
|:----------:|:-----------|
| interval | Time in milliseconds until the next execution of this timer |
| count | Amount of times that the callback will be called(anything below 1 will make it run forever) |
| callback | [TimerCallback](http://shoebill.github.io/apidoc/reference/net/gtaun/shoebill/object/Timer.TimerCallback.html) instance | 