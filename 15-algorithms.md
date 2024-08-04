# dates

## count number of days
```python
if month <= 2:
  m_adj = 0
  y_adj = year - 1
else:
  m_adj = (int)(.4 * month + 2.3)
  y_adj = year
  
index = (int)(y_adj/4.0) - (int)(y_adj/100.0) + (int)(y_adj/400.0)

days = 365 * year + 31 * (month-1) + day + index - m_adj
```
m_adj table:

|month|1|2|3|4|5|6|7|8|9|10|11|12|
|--|--|--|--|--|--|--|--|--|--|--|--|--|
|m_adj|0|0|3|3|4|4|5|5|5|6|6|7|


