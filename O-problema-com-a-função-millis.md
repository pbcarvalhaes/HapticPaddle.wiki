	// the prescaler is set so that the millis timer ticks every MillisTimer_Prescale_Value (64) clock cycles, and the
	// the overflow handler is called every 256 ticks.
	#define MICROSECONDS_PER_MILLIS_OVERFLOW (clockCyclesToMicroseconds(MillisTimer_Prescale_Value * 256))

	// the whole number of milliseconds per millis timer overflow
	#define MILLIS_INC (MICROSECONDS_PER_MILLIS_OVERFLOW / 1000)

	// the fractional number of milliseconds per millis timer overflow. we shift right
	// by three to fit these numbers into a byte. (for the clock speeds we care
	// about - 8 and 16 MHz - this doesn't lose precision.)

	#define FRACT_INC ((MICROSECONDS_PER_MILLIS_OVERFLOW % 1000) >> 3)
	#define FRACT_MAX (1000 >> 3)
	ISR(MILLISTIMER_OVF_vect)
	{
		// copy these to local variables so they can be stored in registers
		// (volatile variables must be read from memory on every access)
		unsigned long m = millis_timer_millis;
		unsigned char f = millis_timer_fract;
		f += FRACT_INC;

		if (f >= FRACT_MAX) 
		{
			f -= FRACT_MAX;
			m = m + MILLIS_INC + 1;
		}
		else
		{
			m += MILLIS_INC;
		}

		millis_timer_fract = f;
		millis_timer_millis = m;
		millis_timer_overflow_count++;
	}

O problema pode ser visto no código acima, disponível em [arduino/wiring.c](https://github.com/arduino/ArduinoCore-avr/blob/master/cores/arduino/wiring.c)

***

O código em questão pode ser simplificado para o seguinte código:

	ISR(MILLISTIMER_OVF_vect)
	{
		unsigned long m = millis_timer_millis;
		unsigned char f = millis_timer_fract;
		f += 3;

		if (f >= 125) 
		{
			f -= 125;
			m = m + 1 + 1;
		}
		else
		{
			m += 1;
		}

		millis_timer_fract = f;
		millis_timer_millis = m;
		millis_timer_overflow_count++;
	}