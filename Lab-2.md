7. What visual effect does this cause, and how many colors are on the screen? Why? 
     instead of displaying a solid yellow color, it displays columns of varying colors. This happens              
     because the color value is incremented every time the subroutine loops.
9. What visual effect does this cause, and how many colors are on the screen? Why? 
     The same thing as before is displayed except this time the colomns appear to be thickers. The lsr
     command causes the current color to be outputted twice before it the color increments.
10. Repeat the above tests with two, three, four, and five lsr instructions in a row. Describe and explain the effect in each case.
      every time lsr is added, the number of similar colored pixels is doubled before it moves onto the
      next color.
      Two - Each color is taking up 4 pixels. 
      Three - Each color is taking up 8 pixels. 
      Four - Each color is taking up 16 pixels.
      Five - Each color is taking up 32 pixels.
11. Repeat the tests using asl instructions instead of lsr instructions. Describe and explain the effect in each case.
      every time asl is used it skips every other color.
      The first asl skips every other color, the second asl skips every fourth color, the third as
      skips every eighth color and so on.
13. The original code includes one iny instruction. Test with one to five consecutive iny instructions. Describe and explain the effect in each case.
      instead of incrememnting once, it increments however many times iny is written which create a cool little animation when the display gets filled

 

