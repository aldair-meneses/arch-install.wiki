# Dual Monitor Setup 
## Dependencies
Visit the [README.MD](https://github.com/aldair-meneses/arch-install#arch-install) page and check the installed tools for GPU management. These tools will be a requirement for this setup to work.<br>
Make sure that you have `xrandr` package installed.

## Commands
Check your monitors info using the command `xrandr --listmonitors`
The output will be similar to this: 

>Monitors: 2<br>
>0: +*eDP-1-1 1920/382x1080/215+0+0  eDP-1-1<br>
>1: +HDMI-0 1366/410x768/230+1920+0  HDMI-0<br>

Check the identifier of your desired monitor and replace it in the command below:<br>
`xrandr --output [identifier-1] --primary  --auto --output [identifier-2] --auto --right-of [identifier-1]`

This will set the first monitor as primary and place the second monitor to the right of it.<br>
You can still use the option `left-of [identifier-1]` to place the second monitor to the left of the main monitor.

### Persistent configuration

To make the config persistent, insert the desired command in your `~/.bash_profile` file. This will ensure that the configuration is applied when the session starts.

The name of the identifier may change when you choose a different GPU. This is what I use in my `~/.bash_profile` file to make sure the configuration works no matter what GPU I choose.

```bash
check_gpu=$(optimus-manager --status | grep -w "Current GPU mode :")
echo $check_gpu
if [[ $check_gpu  == "Current GPU mode : nvidia" ]]
then
        xrandr --output eDP-1-1 --primary  --auto --output HDMI-0 --auto --right-of eDP-1-1
else
	xrandr --output eDP-1 --auto --output HDMI-1-0 --auto --right-of eDP-1
fi
``` 
