from turtle import *
import colorsys

bgcolor("black")
speed(0)
hideturtle() 

spensize(2)

h = 0

for i in range(360):
    
    c = colorsys.hsv_to_rgb(h,1,1)
    pencolor(c)
    
    forward(i * 1.2)
    left(59)
    
    h += 0.005
    
    done()
