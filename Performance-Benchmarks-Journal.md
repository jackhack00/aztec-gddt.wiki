Unless otherwise specified, all runs were relative to a Mac M1 platform, which is a 4+4 core platform

## 11 March 2024

For varying `N_sweep_samples` (`N_t=2, N_s=2`):
- n=1: 0.09s (2*1*2= 4 state measurements, 44P/s)
- n=10: 0.52s (2*10*2= 40 state measurements, 77P/s)
- n=100: 5.85s (2*100*2= 400 state measurements, 68P/s)
- n=200: 12.03s (2*200*2= 800 state measurements, 60P/s)
- n=400: 32.55s (2*400*2= 1600 state measurements, 50P/s)
- n=600: error
- n=1000: error

For varying `N_t` with `N_sweep_samples=10`, `N_s=2`:
- N_t=2: 0.51s (2*10*2= 40 state measurements, 78P/s)
- N_t=20: 2.47s (2*10*2= 400 state measurements, 162P/s)
- N_t=200: 42.72s (2*10*2= 4000 state measurements, 93P/s)

For varying `N_t` with `N_sw=1`, `N_s=10`
- N_t=10: 0.7s (10*1*10= 100 state measurements, 142P/s)
- N_t=100: 6.75s (10*1*100 = 1,000 state measurements, 148P/s)
- N_t=1000: 283.0s (10*1*1000 = 10,000 state measurements, 35P/s)

Last run: N_sw=20, N_s=2, N_t=100: 20.3s (2*20*100= 100 state measurements, 197P/s)