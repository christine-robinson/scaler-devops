# Q9. Advanced Conditional Logic and Exit Codes

- **Type:** MCQ
- **Status:** Solved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577355/assignment/problems/277440)

## Question

The script must print `Ready` only if `/var/log/system.log` exists **and** the current user is `admin`. If either check fails, it must exit with status `1`. Which implementation is correct?

## Options

- [ ] **A**

```bash
if [ -f "/var/log/system.log" ] && [ "$USER" == "admin" ]; then
    echo "Ready"
else
    exit 1
fi
```

- [ ] **B**

```bash
if [[ -d "/var/log/system.log" || "$USER" == "admin" ]]; then
    echo "Ready"
else
    return 1
fi
```

- [ ] **C**

```bash
[ -f "/var/log/system.log" ]
if [ $? -eq 0 ]; then
    echo "Ready"
fi
exit 1
```

- [ ] **D**

```bash
test -f "/var/log/system.log" -o "$USER" == "admin"
if [ $? -eq 0 ]; then echo "Ready"; else exit 1; fi
```
