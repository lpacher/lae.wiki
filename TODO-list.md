# Hands-on labs


# Practicum

### Practicum #9 - delay line

* compare delay-offset with STA value

```
set_case_analysis 0 [get_ports DelaySelect*]
report_timing -from SignalIn -to SignalOut
```