### Simple subnetting

Simple subnetting involves dividing an IP address into multiple subnetworks or subnets by adjusting the subnet mask. Here's a step-by-step summary of how to perform basic subnetting:

Understand IP Address Classes: IP addresses are divided into classes: A, B, and C. Each class has default subnet masks that can be customized for subnetting. It's important to know which class your IP address belongs to.

Choose the Number of Subnets: Determine how many subnets you need. Each subnet will require its own subnet mask and range of IP addresses. Knowing this number will guide your subnetting process.

Determine the Number of Hosts: Decide how many host addresses are required within each subnet. Subtract this number from 2 (2^n, where n is the number of bits needed) to find the number of bits you'll need for the host portion of the subnet mask.

Calculate the New Subnet Mask: Starting with the default subnet mask for your IP address class, identify the bits for the network portion and allocate the remaining bits for the host portion. The number of host bits is determined by the previous step.

Determine the Subnet Addresses: Calculate the increment value for the subnets based on the number of bits used for subnets (2^n, where n is the number of subnet bits). Start subnet addresses with 0 and increment by this value for each new subnet.

Calculate the Range of Host Addresses: Determine the range of host addresses within each subnet. Subtract two from the total number of possible addresses (to exclude the network and broadcast addresses) and start with the first usable address, usually by incrementing from 1.

Assign Addresses and Masks: Assign each subnet address to the corresponding network and configure devices within the subnet with an IP address from the range of host addresses. Use the subnet mask you calculated.

Keep Track of Subnets and Hosts: Create a record of your subnets, their addresses, masks, and the number of hosts they can accommodate to help manage your network effectively.

Testing and Verification: After setting up the subnets, test the connectivity between devices and ensure that routing and communication are functioning correctly. Troubleshoot any issues that may arise.

<html>
<body>
<!--StartFragment-->

CIDR | SUBNET MASK | WILDCARD MASK | # OF IP ADDRESSES | # OF USABLE IP ADDRESSES
-- | -- | -- | -- | --
/32 | 255.255.255.255 | 0.0.0.0 | 1 | 1
/31 | 255.255.255.254 | 0.0.0.1 | 2 | 2*
/30 | 255.255.255.252 | 0.0.0.3 | 4 | 2
/29 | 255.255.255.248 | 0.0.0.7 | 8 | 6
/28 | 255.255.255.240 | 0.0.0.15 | 16 | 14
/27 | 255.255.255.224 | 0.0.0.31 | 32 | 30
/26 | 255.255.255.192 | 0.0.0.63 | 64 | 62
/25 | 255.255.255.128 | 0.0.0.127 | 128 | 126
/24 | 255.255.255.0 | 0.0.0.255 | 256 | 254
/23 | 255.255.254.0 | 0.0.1.255 | 512 | 510
/22 | 255.255.252.0 | 0.0.3.255 | 1,024 | 1,022
/21 | 255.255.248.0 | 0.0.7.255 | 2,048 | 2,046
/20 | 255.255.240.0 | 0.0.15.255 | 4,096 | 4,094
/19 | 255.255.224.0 | 0.0.31.255 | 8,192 | 8,190
/18 | 255.255.192.0 | 0.0.63.255 | 16,384 | 16,382
/17 | 255.255.128.0 | 0.0.127.255 | 32,768 | 32,766
/16 | 255.255.0.0 | 0.0.255.255 | 65,536 | 65,534
/15 | 255.254.0.0 | 0.1.255.255 | 131,072 | 131,070
/14 | 255.252.0.0 | 0.3.255.255 | 262,144 | 262,142
/13 | 255.248.0.0 | 0.7.255.255 | 524,288 | 524,286
/12 | 255.240.0.0 | 0.15.255.255 | 1,048,576 | 1,048,574
/11 | 255.224.0.0 | 0.31.255.255 | 2,097,152 | 2,097,150
/10 | 255.192.0.0 | 0.63.255.255 | 4,194,304 | 4,194,302
/9 | 255.128.0.0 | 0.127.255.255 | 8,388,608 | 8,388,606
/8 | 255.0.0.0 | 0.255.255.255 | 16,777,216 | 16,777,214
/7 | 254.0.0.0 | 1.255.255.255 | 33,554,432 | 33,554,430
/6 | 252.0.0.0 | 3.255.255.255 | 67,108,864 | 67,108,862
/5 | 248.0.0.0 | 7.255.255.255 | 134,217,728 | 134,217,726
/4 | 240.0.0.0 | 15.255.255.255 | 268,435,456 | 268,435,454
/3 | 224.0.0.0 | 31.255.255.255 | 536,870,912 | 536,870,910
/2 | 192.0.0.0 | 63.255.255.255 | 1,073,741,824 | 1,073,741,822
/1 | 128.0.0.0 | 127.255.255.255 | 2,147,483,648 | 2,147,483,646
/0 | 0.0.0.0 | 255.255.255.255 | 4,294,967,296 | 4,294,967,294

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

SUBNET MASK |   | WILDCARD
-- | -- | --
0 | 00000000 | 255 | 11111111
128 | 10000000 | 127 | 01111111
192 | 11000000 | 63 | 00111111
224 | 11100000 | 31 | 00011111
240 | 11110000 | 15 | 00001111
248 | 11111000 | 7 | 00000111
252 | 11111100 | 3 | 00000011
254 | 11111110 | 1 | 00000001
255 | 11111111 | 0 | 00000000

<!--EndFragment-->
</body>
</html>