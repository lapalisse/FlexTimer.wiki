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

## Arduino classic example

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
