# Keyboard Input

[You can watch out this](https://github.com/switchbrew/switch-examples/blob/f252e65ebdc85774bf294820fff147401705268a/hid/read-controls/source/main.c#L36-L66). SwitchPixelGameEngine use it with the same way. (I admit that I am lazy)

**kDown kHeld kUp** is u64 type. You can use it by following.
``` c
    virtual bool OnUserUpdate(float fElapsedTime) override
    {
        if (kDown != kDownOld || kHeld != kHeldOld || kUp != kUpOld)
        {
            if(kDown & KEY_UP) DrawString(ScreenWidth()/2,ScreenWidth()/2,,"UP KEY is down");
            if(kHeld & KEY_UP) DrawString(ScreenWidth()/2,ScreenWidth()/3,,"UP KEY is held");
            if(kUp& KEY_UP) DrawString(ScreenWidth()/2,ScreenWidth()/4,,"UP KEY is held");
        }
        return true;
    }
```