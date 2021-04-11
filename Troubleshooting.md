### Connect to the pi remotely

SSH on the local WiFi the pi is connected to
```
ssh pi@10.0.0.186
```

### Check if the npm server is running

PM2 schedules when the pi starts up. Use the following to check for running apps
```
pm2 list
```

If the app is active try hitting a GET endpoint
```
curl localhost:3000/preferences
```

If the server responds back, try hitting the same endpoint from another computer on the same WiFi
```
curl http://10.0.0.186:3000/preferences
```