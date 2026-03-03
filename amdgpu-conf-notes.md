```
root@livecd /h/g/Desktop# cat /usr/local/share/X11/xorg.conf.d/10-amdgpu.conf
Section "OutputClass"
	Identifier "AMDgpu"
	MatchDriver "amdgpu"
	Driver "amdgpu"
	Option "HotplugDriver" "amdgpu"
EndSection
root@livecd /h/g/Desktop# 
```