# 1. Fork this repo 

# 2. Modify action file

To enable custom build, you should set `UPLOAD_USER_FIRMWARE` in `.github/workflows/main.yml`:

![image](https://user-images.githubusercontent.com/17078589/103153990-a95a4580-47cf-11eb-9bed-6ddff9a012c7.png)

```yaml
env:
  UPLOAD_USER_FIRMWARE: true
```

# 3. Enable workflow

Go to the action page and allow workflow operations:
![image](https://user-images.githubusercontent.com/17078589/103153907-11f4f280-47cf-11eb-84cd-cb27b63b6d21.png)

# 4. Do anything and enjoy it!

When your commit are pushed, the github action will compile and publish firewarm to the release.

![image](https://user-images.githubusercontent.com/17078589/103153972-8d56a400-47cf-11eb-97f9-5b6ae8bfd4e6.png)


