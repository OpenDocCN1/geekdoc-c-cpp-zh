```
if (bv > wv)
    cout << "reduce brake force!" << endl;
else
    cout << "reduce acceleration force!" << endl;
}
void start_engine () {
    float rps, wv, bv;
    rps = wheel_sensor();
    wv = wheel_velocity(rps);
    bv = body_velocity();
    error_detection (wv, bv);
}
void main() {
    start_engine();
}
```

A very similar Scheme program can be constructed using the modular design. For every C++ function, we define a global procedure.

```
(define mile-inch 63360.0)
(define pi 3.1416)
(define wheel-diameter 15) ; inches
(define wheel-sensor (lambda ()
    (begin (display "get rotations per second: ")
        (read)))
(define wheel-velocity (lambda (rps) ; miles per hour
    /* (* pi wheel-diameter rps 3600)
    mile-inch) )
(define body-velocity (lambda ()
    (begin (display "get miles per hour: ")
        (read)))
(define error-detection (lambda(wv bv)
    (if (< (abs (- bv wv)) 0.01) ; 0.01 is the tolerance
        (write "no action")
        (if (> bv wv)
            (write "reduce brake force!")
            (write "reduce acceleration force!"))))
(define start-engine (lambda ()
    (error-detection (wheel-velocity (wheel-sensor))
        (body-velocity))))
(define main (lambda ()
    (start-engine)))
(main)
```