# Introduction

Why did I do this library?

# Getting Started with version 1.0

Version 1 of the FlexTimer library is meant for the Arduino environment. It is extremely simple, yet powerful. It's aim is to facilitate the handling of repeating tasks, and do this in an elegant way by hiding all the difficulties (like time value going back to zero).

"Version 1" has a limited set of functionalities, and it is strongly discouraged to add any new functionality to this version. The idea behind this is to keep it as small as possible. The C language has been chosen for this version, and I think it is meaningful to leave it like that. The algorithm used has a few limitations, but it has been a choice mainly driven by simplicity.

If you want more functionalities, go have a look at "version 2", or C++ oriented versions...

I believe you will find it simple to use and flexible enough for most needs.

## Example1: displaying a message every 100ms

    void do_it() {
        printf("Message every 100ms\n");
    }
    
    void setup() {
        FT_init();
    
        FT_insert_timer(100, FT_RUN_FOREVER, &do_it, NULL);
    }
    
    void loop() {
        FT_check_and_do();
    }

## Example2: two different messages with a parameter

Note the use of the function FT_sleep_and_do() instead of FT_check_and_do(): this one does a sleep, until it's time to do something: the calculation of the duration of the sleep is automatic and supposedly optimal, yet it is still simple.

    void do_it(void* param) {
        char* msg = (char*)param;
        printf("Message: %s\n", msg);
    }
    
    char msg1[] = "Bonjour";
    char msg2[] = "Salut";
    
    void setup() {
        FT_init();

        FT_insert_timer(100, FT_RUN_FOREVER, &do_it, msg1);
        FT_insert_timer(33, FT_RUN_FOREVER, &do_it, msg2);
    }
    
    void loop() {
        FT_sleep_and_do();
    }

## Arduino classic LED example

    int ledState = LOW;
    
    void blink() {
        if (ledState == LOW) {
            ledState = HIGH;
        } else {
            ledState = LOW;
        }
        digitalWrite(13, ledState);
    }
    
    void setup() {
        FT_init();
        
        FT_insert_timer(1000, FT_RUN_FOREVER, &blink, NULL);
    }
    
    void loop() {
        FT_wait_and_do();
    }

## Arduino not so classic LED example

Every 3 seconds, blink 10 times during one second! Note the use of the constant FT_ONE_SECOND: this value is independant of the length of the time unit used...

    int led = 13;
    int state = 0;
    
    void blink() {
        if (state == 0) {
            digitalWrite(led, HIGH);
        } else {
            digitalWrite(led, LOW);
        }
        state = 1 - state;
    }
    
    void blink_10_times_during_one_second() {
        FT_insert_timer(FT_ONE_SECOND/20, 20, &blink, NULL);
    }
    
    void setup() {
        FT_init();
        
        FT_insert_timer(3*FT_ONE_SECOND, FT_RUN_FOREVER, &blink_10_times_during_one_second, NULL);
    }
    
    void loop() {
        FT_wait_and_do();
    }

## Arduino many LEDs at random speeds example

    typedef struct LED {
        int pin;
        int state;
    } LED;
    
    void blink(void* param) {
        LED led = (LED*)param;

        if (led->state == 0) {
            digitalWrite(led->pin, HIGH);
        } else {
            digitalWrite(led->pin, LOW);
        }
        led->state = 1 - led->state;
    }
    
    const int N = 10;
    
    void setup() {
        LED leds[N];
        int i;
        
        FT_init(); 
        
        for (i = 0; i < N; i++) {
            leds[i].state = 0;
            leds[i].pin = 13 + i;
            FT_insert_timer(random(1, FT_ONE_SECOND), FT_RUN_FOREVER, &blink, leds[i]);
        }
    }
    
    void loop() {
        FT_wait_and_do();
    }
    // Now, try to do this without this library, and you'll understand...
    // And, it handles 32-bit overflow automatically!


## Arduino many LEDs + change the speed of blinking every 3 seconds!

    typedef struct LED {
        int pin;
        int state;
    } LED;
    
    void blink(void* param) {
        LED led = (LED*)param;

        if (led->state == 0) {
            digitalWrite(led->pin, HIGH);
        } else {
            digitalWrite(led->pin, LOW);
        }
        led->state = 1 - led->state;
    }
    
    const int N = 10;
    
    void change_speeds(void* param) {
        FT_timer *timer = (FT_timer_t)param;

        for (int i = 0; i < N; i++) {
            timer->delay = random(1, FT_ONE_SECOND);
        }
    }
    
    void setup() {
        LED leds[N];
        FT_timer_t timers[N];
        int i;
        
        FT_init(); 
        
        for (i = 0; i < N; i++) {
            leds[i].state = 0;
            leds[i].pin = 13 + i;
            timers[i] = FT_insert_timer(random(1, FT_ONE_SECOND), FT_RUN_FOREVER, &blink, leds[i]);
        }
        
        FT_insert_timer(3*FT_ONE_SECOND, FT_RUN_FOREVER, &change_speeds, timers);
    }
    
    void loop() {
        FT_wait_and_do();
    }


## Arduino pass an int
    
    void blink(void* param) {
        int led = &((int*)param);

       ???
    }
    
    void setup() {
        LED leds[N];
        FT_timer_t timers[N];
        int int_value = 5;
        
        FT_init(); 
        
        timers[i] = FT_insert_timer(random(1, FT_ONE_SECOND), FT_RUN_FOREVER, &blink, &int_value);
        
        FT_insert_timer(3*FT_ONE_SECOND, FT_RUN_FOREVER, &change_speeds, timers);
    }
    
    void loop() {
        FT_wait_and_do();
    }

## Arduino infinite timer stopping
    
    void blink(void* param) {
        if (???) {
            t->repeat = 0;
        }
    }
    
    void setup() {
        int n = 100000;
        
        FT_init(); 
        
        FT_insert_timer(3*FT_ONE_SECOND, FT_RUN_FOREVER, &stop_after_1000, NULL);
    }
    
    void loop() {
        FT_wait_and_do();
    }


[About the author](About_the_author)