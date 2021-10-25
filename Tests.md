### Cycle test (`Cycle.actor.cpp`): failing with error "Cycle got longer/shorter"

This means there is data corruption in the DB. The cycle test has a loop: e.g., `a->b->c->...->a`, and the test random choose 5 nodes and switch their pointers, but keep the loop structure. In the end of the test, check the number of nodes remains the same.