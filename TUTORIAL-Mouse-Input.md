# Keyboard Input
[You can watch out this](https://github.com/switchbrew/switch-examples/blob/f252e65ebdc85774bf294820fff147401705268a/hid/touch-screen/source/main.c#L24-L52). SwitchPixelGameEngine use it with the same way. (I admit that I am lazy)

**mouse_pos_x** is **x** 

**mouse_pos_y** is **y**

`touch_count != prev_touchcount` determine if clicked

``` c
        //mouse input
        //if  touch_count != prev_touchcount means mouse touch ! 
        if (touch_count != prev_touchcount)
        {
            prev_touchcount = touch_count;
            //replace here for your code 
            char t1[10];
            sprintf(t1,"%d %d",mouse_pos_x ,mouse_pos_y);
            DrawString(ScreenWidth()/4,ScreenWidth()/4,std::string("mouse pos is ")+std::string(t1));
        } 
```