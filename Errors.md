### No bundle URL present
- kill the processes
  ```
  $ sudo lsof -i:8081 | awk '{print $2}' | grep -v PID | xargs kill -9
  ```
