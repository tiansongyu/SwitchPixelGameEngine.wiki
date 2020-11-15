# Keyboard Input

You can use keyboard by following.

You can find the keyboard from [here](https://github.com/switchbrew/libnx/blob/2fdae0db524621ab6e28e9ee3c54324b6e0f2ea9/nx/include/switch/services/hid.h#L246-L295).


**kDown kHeld kUp** is a u64 type data. 
``` c
    virtual bool OnUserUpdate(float fElapsedTime) override
    {
        if(KeyDown(KEY_UP)) 
            DrawString(0,ScreenHeight()/2,"UP KEY is down");
            //or do something
        if(KeyUp(KEY_UP)) 
            DrawString(0,ScreenHeight()/3,"UP KEY is kUp");
        if(KeyHeld(KEY_UP)) 
            DrawString(0,ScreenHeight()/4,"UP KEY is held");
        return true;
    }
```