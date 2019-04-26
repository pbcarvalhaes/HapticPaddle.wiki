
> // the whole number of milliseconds per millis timer overflow
>
> #define MILLIS_INC (MICROSECONDS_PER_MILLIS_OVERFLOW / 1000)
>
> // the fractional number of milliseconds per millis timer overflow. we shift right
> // by three to fit these numbers into a byte. (for the clock speeds we care
> // about - 8 and 16 MHz - this doesn't lose precision.)

> #define FRACT_INC ((MICROSECONDS_PER_MILLIS_OVERFLOW % 1000) >> 3)
> #define FRACT_MAX (1000 >> 3)
> f += FRACT_INC;
>
> if (f >= FRACT_MAX) 
> {
>   f -= FRACT_MAX;
>   m = m + MILLIS_INC + 1;
> }
> else
> {
>   m += MILLIS_INC;
> }
>
> millis_timer_fract = f;
> millis_timer_millis = m;
> millis_timer_overflow_count++;

O problema pode ser visto no código disponível em [arduino/wiring.c](https://github.com/arduino/ArduinoCore-avr/blob/master/cores/arduino/wiring.c)