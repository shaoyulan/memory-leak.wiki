## DOM Element Memory leak截圖說明
* 將el移除後未將變數釋放，因此仍會被保留在memory
![](https://github.com/shaoyulan/memory-leak/blob/main/screenshot2.PNG)

## AAAObject Memory leak 截圖說明
* AAAObjecy為本次操作造成的memory leak物件
* AAAObject被存在aaa變數中
* index.html第35行是造成AAAObject變數仍然被保留在memory的原因

![](https://github.com/shaoyulan/memory-leak/blob/main/screenshot.PNG)



