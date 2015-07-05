# Getting Started

## Example1: displaying a message every 100ms

    void do_it() {
        printf("Message every 100ms\n");
    }
    
    void setup() {
        FT_init_timers();
    
        FT_insert_timer(100, RUN_FOREVER, &do_it, NULL);
    }
    
    void loop() {
        FT_check_and_do();
    }

## Example2: two different messages with a parameter

    void do_it(void* param) {
        char* msg = (char*)param;
        printf("Message: %s\n", msg);
    }
    
    char msg1[] = "Bonjour";
    char msg2[] = "Salut";
    
    void setup() {
        FT_init_timers();

        FT_insert_timer(100, RUN_FOREVER, &do_it, msg1);
        FT_insert_timer(33, RUN_FOREVER, &do_it, msg2);
    }
    
    void loop() {
        FT_check_and_do();
    }

## Arduino classic LED example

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
    
    void setup() {
        FT_init_timers();
        
        FT_insert_timer(1000, FT_RUN_FOREVER, &blink, NULL);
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
        
        FT_init_timers(); 
        
        for (i = 0; i < N; i++) {
            leds[i].state = 0;
            leds[i].pin = 13 + i;
            FT_insert_timer(random(1000), FT_RUN_FOREVER, &blink, leds[i]);
        }
    }
    
    void loop() {
        FT_wait_and_do();
    }
