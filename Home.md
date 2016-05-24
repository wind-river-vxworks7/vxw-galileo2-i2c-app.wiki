# Galileo Gen2 I2C Bus Example

## Introduction

This document describes an example program that demonstrates the use of I2C Bus on an Intel Galileo Gen2 board.  It uses the VxWorks-7 I2C interface to control a I2C LCD display.

## Required Hardware

In order to run this example you need:

* Intel Galileo Gen2 board connected to the Helix Application Cloud.
* A [Grove Base Shield](http://www.seeedstudio.com/depot/Grove-Base-Shield-p-754.html) plugged into the Galileo expansion connector
* A [Grove RGB LCD](http://www.seeedstudio.com/depot/Grove-LCD-RGB-Backlight-p-1643.html) plugged into one of the I2C connectors of the Grove Base Shield

Connect the supplied cable (not shown) between any one of the I2C ports (highlighted) and the LCD.

![](https://github.com/wind-river-vxworks7/vxw-galileo2-i2c-app/blob/master/images/intel-galileo-gen2-i2c.png)


## Create the Project

From the Helix App Cloud select __Create new project__. When the dialog box appears, enter a __Project name__, and select the _GalileoI2C_ example from the drop-down of __Project templates__.

## Example Walk Through

The Grove RGB LCD has two I2C controllers on it, one for the Hitachi HD44780 LCD itself and another for the NXP PCA9633 RGB LED controller. They are setup as follows

| Device | I2C Address|
|:--------:|:-------:|
|LCD       | 0x3e    | 
|RGB       | 0x60    |

The I2C related functions are all in the file lcdutils.c.  The main() program makes a variety of calls into functions in lcdutils.c to control the LCD and backlight.  

### Step 1 - Open the I2C devices

The example will create two file descriptors, `lcd_fd` for the LCD device and `rgb_fd`  for the RGB device. Each file descriptor requires two operations to set it up.  One to get a file descriptor and another to set the I2C slave address for that descriptor.  The example does this all in the `lcd_open()` function:

``` cpp
static int lcd_fd;
static int rgb_fd;
int lcd_open()
   {
   /* Create the LCD display file descriptor. Device 0x3e  */
    lcd_fd = open("/dev/i2c-0", O_RDWR);
    if (lcd_fd == -1)
        lcd_err_exit("Error opening I2C Bus");


    if (ioctl(lcd_fd, I2C_SLAVE, 0x3e) < 0)
        lcd_err_exit("Error setting LCD I2C address");

    /* Create the LCD RGB Backlight file descriptor. Device 0x62 */
    rgb_fd = open("/dev/i2c-0", O_RDWR);
    if (rgb_fd == -1)
        lcd_err_exit("Error opening I2C Bus");


    if (ioctl(rgb_fd, I2C_SLAVE, 0x62) < 0)
        lcd_err_exit("Error setting RGB I2C address");

    return(0);
   } 
```
### Step 2 - Write single byte commands

The LCD controller accepts single byte commands to control characteristics of the device such as cursor mode, cursor position, etc.  The example program uses the `lcd_command()` function to send these.  However, a complete I2C write operation has at least 3 parts.  A device address, a device register offset, and a data value.  The device address is already built into the file descriptor.  We need to create a short packet with the register offset (0x00 in this case) and the data value.

``` cpp
   void lcd_command(unsigned char value)
{
    unsigned char data[2];

    data[0] = 0x00;     // Control byte, (Do not set MSB as indicated in docs)
    data[1] = value;    // Data byte

    if (write(lcd_fd, data, 2) != 2)
        lcd_err_exit("Error sending LCD command");
 
     ....
     
```


### Step 3 - Writing multi-byte messages

Just as in single byte commands, the I2C bus expects at least 3 bytes in a packet.  In the case of the LCD controller, writing to its display (DDRAM) requires us to set the register offset (0x40) and the data string.  We don't have to set the DDRAM offset for each byte written.  The LCD controller will auto-increment the DDRAM address for multi-byte writes.

``` cpp
void lcd_write(unsigned char *value, int len)
    {
    unsigned char data[128] = {0};
    int i;
    int wr_len;

    if (len > 127)
        return;

    data[0] = 0x40;             // RS signal set

    for (i=1; i<=len; i++)
        data[i] = value[i-1];

    wr_len = i;
    if (write(lcd_fd, data, wr_len) != wr_len) // Write the whole thing
        lcd_err_exit("Error sending LCD command");
    
    ....
```

### Step 4 - Setting the Backlight Color

The `lcd_set_color()` function sets the backlight color of the device.  We've included it here because it is a good example of writing a sequence of bytes to a I2C device.  Otherwise, it is not all that different from the `lcd_command()` function:

``` cpp
void lcd_set_color(unsigned char red, unsigned char green, unsigned char blue)
   {
   char data[2];


   data[0] = 0;
   data[1] = 0;
   if (write(rgb_fd, data, 2) != 2)    
        lcd_err_exit("Error sending command to RBG controller");

    data[0] = 0;
    data[1] = 1;
    if (write(rgb_fd, data, 2) != 2)    
       lcd_err_exit("Error sending command to RBG controller");

    data[0] = 8;
    data[1] = 0xaa;
    if (write(rgb_fd, data, 2) != 2)    
       lcd_err_exit("Error sending command to RBG controller");

   data[0] = 4;
   data[1] = red;
   if (write(rgb_fd, data, 2) != 2)    
        lcd_err_exit("Error settingRBG controller red level");

    data[0] = 3;
    data[1] = green;
    if (write(rgb_fd, data, 2) != 2)    
         lcd_err_exit("Error setting RBG controller green level") ;

    data[0] = 2;
    data[1] = blue;
    if (write(rgb_fd, data, 2) != 2)    
        lcd_err_exit("Error setting RBG controller blue level");
}

```

## Further Reading

Most of the physical pins on the Galileo Gen2 Board can perform more than one function.  The GPIO device driver is used to "steer" signals through various multiplexers and level-shifters to accomplish this.  Here are some good references:


* [I2C Overview](http://en.wikipedia.org/wiki/I²C) Explains the Basics of I2C
* [RGB Device Data Sheet](http://www.nxp.com/documents/data_sheet/PCA9633.pdf) Details for programming the LCD Backlight controller.
* [LCD Device Data Sheet](https://www.sparkfun.com/datasheets/LCD/HD44780.pdf) Details for programming the LCD controller.
* [Emutex Labs Getting Started With Intel Galileo Gen 2](http://www.emutexlabs.com/component/content/article?id=203:getting-started-with-intel-galileo-gen-2) This is a great page that describes how to use the board from Arduino or Linux.  VxWorks-7 follows what it says about Linux.
* [Galileo Gen2 Schematics](http://download.intel.com/support/galileo/sb/galileo_fabh_schem_120514.pdf) for those like "Luke" that "use the source".   


