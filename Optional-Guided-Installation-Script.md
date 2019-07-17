We made an installer to get you up and running as quickly as we can! After you make a robot on the site, all you need to do is follow the on-screen prompts.

1. Copy and paste this command into a terminal. This is best handled via SSH.

```sh
wget -O - https://raw.githubusercontent.com/remotv/controller/master/scripts/install.sh | bash -
```

2. If you are ready to install, press `enter` on your keyboard.
   ![](https://i.imgur.com/YDnzbwD.png)

3. Enter the username you signed up for remo.tv with.
   ![](https://i.imgur.com/ndBkx3d.png)

4. Enter your robots API key. You can get this by clicking on your robot in the channels list.
   ![](https://i.imgur.com/4oYlKMo.png)

5. Select your robot type. **YOU NEED TO SELECT YOUR CHOICE WITH `SPACE` BEFORE PRESSING `ENTER`.**
   ![](https://i.imgur.com/vDybq9g.png)

6. Installation is now complete. It's safe to reboot your robot; or you can run it manually by running `python controller.py` in the `remotv` directory.
   ![](https://i.imgur.com/AA3bmEc.png)
