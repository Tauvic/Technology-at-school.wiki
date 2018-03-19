Source: http://download.makeblock.com/Modules/Me%20Line%20Follower%20Array/firmware.c

`
/********************************************************************************************************************************************
                          Me Line Follower Array V1.0 module communication sequence diagram

 â”â”‘                    â”â”â”â”â”â”â”‘                    â”â”â”â”â”â”â”‘   ---  Data 1 -- Data 2 -- Data 3 --- â”â”‘          â”â”-------â”â”
   â”ƒ                    â”ƒ          â”ƒ                    â”ƒ          â”ƒ   ---  Data 1 -- Data 2 -- Data 3 ---   â”ƒ          â”ƒ              
   â”ƒ                    â”ƒ          â”ƒ                    â”ƒ          â”ƒ   ---  Data 1 -- Data 2 -- Data 3 ---   â”ƒ          â”ƒ              
   â”ƒ                    â”ƒ          â”ƒ                    â”ƒ          â”ƒ   ---  Data 1 -- Data 2 -- Data 3 ---   â”ƒ          â”ƒ              
   â”ƒ                    â”ƒ          â”ƒ                    â”ƒ          â”ƒ   ---  Data 1 -- Data 2 -- Data 3 ---   â”ƒ          â”ƒ              
   â”•â”â”â”--------â”â”â”â”™          â”•â”â”â”â”â”â”â”â”â”â”â”™          â”•â” ---  Data 1 -- Data 2 -- Data 3 ---   â”•â”â”â”â”â”â”™              

   |<------- 1ms ------->|<-- 50us ->|<------ 100us ------>|<-- 50us ->|<------ DATA (3* 8bit,  MSB first) --------|<-- 50us ->|
   |                                 |                                                                                               |
   |                                 |                                                                                               |
   |                                 |                                                                                               |
   |<------------ Master ----------->|<------------------------------------------ Slave -------------------------------------------->|



bit ---> 0 :
        â”‘          â”â”â”â”â”‘
        â”ƒ          â”ƒ      â”ƒ
        â”ƒ          â”ƒ      â”ƒ
        â”ƒ          â”ƒ      â”ƒ
        â”ƒ          â”ƒ      â”ƒ
        â”•â”â”â”â”â”â”™      â”•

        |<-- 50us ->|< 27us >|



bit ---> 1 :
        â”‘          â”â”â”â”â”â”â”â”â”‘
        â”ƒ          â”ƒ              â”ƒ
        â”ƒ          â”ƒ              â”ƒ
        â”ƒ          â”ƒ              â”ƒ
        â”ƒ          â”ƒ              â”ƒ
        â”•â”â”â”â”â”â”™              â”•

        |<-- 50us ->|<---- 70us --->|

**********************************************************************************************************************************************/
`


#include <51.h>
#include "intrins.h"
#include "wdt.h"

sbit s1 = P1^4;
sbit s2 = P1^3;
sbit s3 = P1^2;
sbit s4 = P5^5;
sbit s5 = P1^0;
sbit s6 = P1^1;

sbit SIG_Pin = P3^0;

void Delay_1ms()		//@11.0592MHz
{
	unsigned int i, j;

	_nop_();
	i = 1;
	j = 848;
	do
	{
		while (--j);
	} while (--i);
}


void Delay_100us()		//@11.0592MHz
{
	unsigned int i, j;

	_nop_();
	i = 1;
	j = 83;
	do
	{
		while (--j);
	} while (--i);
}


void Delay_70us()		//@11.0592MHz
{
	unsigned int i, j;

	_nop_();
	i = 1;
	j = 58;
	do
	{
		while (--j);
	} while (--i);
}


void Delay_50us()		//@11.0592MHz
{
	unsigned char i, j;

	_nop_();
	i = 1;

	j = 134;
	do
	{
		while (--j);
	} while (--i);
}


void Delay_27us()		//@11.0592MHz
{
	unsigned char i, j;

	_nop_();
	i = 1;

	j = 71;
	do
	{
		while (--j);
	} while (--i);
}


void main()
{
	unsigned char k;
	unsigned char Master_Input_Flag = 0;
	unsigned char Line_Sensor_Code = 0x00;
	unsigned char Line_Sensor_Inverse_Code = 0x00;
	unsigned char Checksum_Number = 0x00;

	while(1)
	{
		SIG_Pin = 1;

		Line_Sensor_Code = 0x00;
		if(s1 == 1) { Line_Sensor_Code |= (0x01 << 0); }
		if(s2 == 1) { Line_Sensor_Code |= (0x01 << 1); }
		if(s3 == 1) { Line_Sensor_Code |= (0x01 << 2); }
		if(s4 == 1) { Line_Sensor_Code |= (0x01 << 3); }
		if(s5 == 1) { Line_Sensor_Code |= (0x01 << 4); }
		if(s6 == 1) { Line_Sensor_Code |= (0x01 << 5); }

		Line_Sensor_Inverse_Code = ~Line_Sensor_Code;
		Checksum_Number = Line_Sensor_Inverse_Code - Line_Sensor_Code;

		if(SIG_Pin == 0)
		{
			Delay_1ms();
			if(SIG_Pin == 1)
			{
				Master_Input_Flag = 1;
				Delay_50us();
			}
			else
			{
				Master_Input_Flag = 0;
			}
		}

		if(Master_Input_Flag == 1)
		{
			SIG_Pin = 0;
			Delay_100us();
			SIG_Pin = 1;
			Delay_50us();

			for(k=0;k<8;k++)
			{
				SIG_Pin = 0;
				Delay_50us();
				SIG_Pin = 1;
				if((Line_Sensor_Code & (0x80 >> k)) == (0x80 >> k))
				{
					Delay_70us();
				}
				else
				{
					Delay_27us();
				}
			}

			for(k=0;k<8;k++)
			{
				SIG_Pin = 0;
				Delay_50us();
				SIG_Pin = 1;
				if((Line_Sensor_Inverse_Code & (0x80 >> k)) == (0x80 >> k))
				{
					Delay_70us();
				}
				else
				{
					Delay_27us();
				}
			}

			for(k=0;k<8;k++)
			{
				SIG_Pin = 0;
				Delay_50us();
				SIG_Pin = 1;
				if((Checksum_Number & (0x80 >> k)) == (0x80 >> k))
				{
					Delay_70us();
				}
				else
				{
					Delay_27us();
				}
			}

			SIG_Pin = 0;
			Delay_50us();

			SIG_Pin = 1;
			Master_Input_Flag = 0;
		}
	}

}




Solution:
https://www.sparkfun.com/products/13582
https://www.youtube.com/watch?v=nJpEkAQbw-U

