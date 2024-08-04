# dates

```python
if month <= 2:
  mhold = 0
  yhold = year - 1
else:
  mhold = (int)(.4 * month + 2.3)
  yhold = year
  
index = (int)(yhold/4.0) - (int)(yhold/100.0) + (int)(yhold/400.0)

days = 365 * year + 31 * (month-1) + day + index - mhold
```
mhold table:

![image](https://gist.github.com/assets/37038999/d033bf5e-328d-4123-a509-a677ec8eac2a)
