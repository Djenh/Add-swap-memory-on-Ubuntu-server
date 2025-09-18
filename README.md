
# Add swap memory on Ubuntu server
## Next.js build worker exited with code: null and signal: SIGKILL
While deploying a NextJS app on Ubuntu server, you may encounter an error with error code **SIGKILL** 
This means that you are running out of memory or CPU limit. Here is step-by-step guide to solve this issue


### **Step 1 : Check Available Memory**

Check disk space first:
``` console
df -h
```

Verify Swap: 
``` console
free -h
```

### **Step 2 : Add Swap Space (Recommended for Low-Memory VPS)**

Create a 4GB swap file
``` console
fallocate -l 4G /swapfile
```

Secure the swap file
``` console
chmod 600 /swapfile
```

Set up the file as swap
``` console
mkswap /swapfile
```

Enable swap immediately
``` console
swapon /swapfile
```

Ensure that swap is enabled after reboot
``` console
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```


### **Step 3 : Build your app again**

Remove .next/ folder
``` console
rm -rf .next/
```
Build the app
``` console
npm run build
```
If the build doesn't work now, you need to provide more CPU and/or more memory (RAM and disk).

