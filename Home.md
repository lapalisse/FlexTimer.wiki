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
        FT_check_for_interrupts();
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

        FT_insert_timer(100, RUN_FOREVER, &do_it, &msg1);
        FT_insert_timer(33, RUN_FOREVER, &do_it, &msg2);
    }
    
    void loop() {
        FT_check_for_interrupts();
    }
