# MatrixWeb
MatrixWeb is an application that controlls a LED matrix. The led matrix needs to be controlled over the [USM](https://github.com/yannikHoeflich/USM) protocol. 

The controlling is splitted into two parts. 

#### The micro controller
The micro controller is directly connected to the LED-Matrix. It supports the USM protocol. That means it can receive basic commands, like playing a gif and can respond with information, like the size.

#### The main controller
This si what this repository does. It manages the LED-Matrix (or multiple). It also is connectewd with the Internet and can fetch data, like the weather and created GIFs out of it. Which get send to the micro contoller. 

To get a full feature overview get to [Features](/Features.md)