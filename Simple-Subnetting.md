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

### Selecting the correct subnet mask

Selecting the correct subnet mask is a crucial part of IP address planning and network design. Here's a summary of how to choose the appropriate subnet mask:

Determine Your Network Size:

Calculate the number of devices or hosts that will be on the network. This will help you understand the size of your network.

Identify Your IP Address Class:

Determine whether your IP addresses fall into Class A, Class B, or Class C. This information will help you understand the default subnet mask for your address range.

Consider Future Growth:

Anticipate the future growth of your network. Choose a subnet mask that allows for additional IP addresses if needed.
Balance Subnet Size and Address Efficiency:

Determine the balance between the number of subnets and the number of hosts per subnet. Smaller subnets (more bits for subnets) offer more subnets but fewer hosts per subnet, while larger subnets (fewer bits for subnets) provide more hosts per subnet but fewer subnets.

Use CIDR Notation (Optional):

Consider using CIDR (Classless Inter-Domain Routing) notation to express subnet masks more succinctly. For example, "/24" is equivalent to a subnet mask of 255.255.255.0.

Calculate Subnet Mask:

Based on the number of subnets and hosts per subnet you need, calculate the subnet mask. Use the formula 2^n - 2 to determine the number of host addresses per subnet, where "n" is the number of host bits. Then, choose a subnet mask that provides the desired number of subnets and hosts per subnet while adhering to your IP address class.

Test and Verify:

After selecting a subnet mask, test it in your network environment to ensure it meets your requirements. Make sure it allows for the desired number of subnets and hosts.

Documentation and Record-Keeping:

Keep thorough records of your subnetting plan, including the chosen subnet masks, subnet addresses, and the number of hosts per subnet. Documentation will help with network management and troubleshooting.

### Identifying the Network Address (all 0's in Host ID)

Understand IP Address Structure:

Recognize that an IP address consists of two parts: the network portion and the host portion. The subnet mask defines the boundary between these two parts.

Review Subnet Mask:

Look at the subnet mask associated with the IP address. The subnet mask contains a series of 1s followed by a series of 0s. The 1s represent the network bits, and the 0s represent the host bits.

Identify Network Bits:

Determine the number of network bits in the subnet mask. Count the consecutive 1s in the subnet mask. The number of 1s indicates the length of the network portion.

Extract Network Address:

Extract the network address by taking the portion of the IP address corresponding to the network bits in the subnet mask. Set all bits in the host portion to 0.

Example Calculation:

For example, if you have an IP address of 192.168.1.25 with a subnet mask of 255.255.255.0 (/24), the network bits are the first 24 bits (3 octets). To calculate the network address, set all bits in the host portion to 0, resulting in 192.168.1.0.

CIDR Notation (Optional):

If you're working with CIDR notation (e.g., /24), the number after the slash indicates the length of the network prefix. In this case, /24 means the first 24 bits represent the network, and the remaining bits are for hosts.

Network Address Boundary:

Understand that the network address represents the beginning or boundary of a network segment. It is the address used to identify the network as a whole.

Verification:

Verify your calculated network address against any documentation or tools available in your network management environment to ensure accuracy.

### Identifying the Broadcast Address (all 1's in the Host ID)

Understand IP Address Structure:

Recognize that an IP address is composed of two parts: the network portion and the host portion. The subnet mask defines the boundary between these two parts.

Review Subnet Mask:

Examine the subnet mask associated with the IP address. The subnet mask contains a series of 1s followed by a series of 0s. The 1s represent the network bits, and the 0s represent the host bits.

Identify Host Bits:

Determine the number of host bits in the subnet mask by counting the consecutive 0s following the network bits.

Create the Broadcast Address:

To identify the broadcast address, set all bits in the host portion to 1, while retaining the network portion as is, as defined by the subnet mask.

Example Calculation:

For instance, if you have an IP address of 192.168.1.25 with a subnet mask of 255.255.255.0 (/24), the network bits are the first 24 bits (3 octets), and the host bits are the last 8 bits. To calculate the broadcast address, set all 8 host bits to 1, resulting in 192.168.1.255.

CIDR Notation (Optional):

If working with CIDR notation (e.g., /24), the number after the slash denotes the length of the network prefix. In this case, /24 means the first 24 bits represent the network, and the remaining 8 bits are for hosts.

Broadcast Address Usage:

The broadcast address is used to send data to all devices within a specific network segment. Any data sent to this address is received by all devices on the same network.

Verification:

Verify your calculated broadcast address against any documentation or tools available in your network management environment to ensure accuracy.

### Identifying useable host ranges in a subnet

Understand IP Address Structure:

An IP address consists of two parts: the network portion and the host portion. The subnet mask separates these two parts, and understanding this division is crucial.

Review Subnet Mask:

Examine the subnet mask associated with the subnet. The subnet mask consists of a series of 1s followed by a series of 0s. The 1s represent the network bits, and the 0s represent the host bits.

Identify Host Bits:

Determine the number of host bits in the subnet mask by counting the consecutive 0s that follow the network bits.

Calculate Usable Host Range:

To find the usable host range, set the first address in the range to the network address plus one and set the last address to the broadcast address minus one.

Example Calculation:

For example, if you have a subnet with a network address of 192.168.1.0 and a broadcast address of 192.168.1.255, and the subnet mask is /24 (or 255.255.255.0), the usable host range is from 192.168.1.1 to 192.168.1.254. These addresses are available for assigning to devices in the subnet.

CIDR Notation (Optional):

If you're working with CIDR notation (e.g., /24), the number after the slash indicates the length of the network prefix. In this case, /24 means the first 24 bits are for the network, leaving 8 bits for hosts.

Usable Host Range Purpose:

The usable host range is the range of IP addresses within the subnet that can be assigned to individual devices. It excludes the network and broadcast addresses, which have specific purposes.

Verification:

Verify your calculated usable host range against any documentation or tools available in your network management environment to ensure accuracy.

### Reserved "private" IP addresses

Reserved "private" IP addresses refer to a range of IP addresses designated for use in private, local area networks (LANs) that are not intended to be routable on the public internet. These addresses are defined by RFC 1918. Here's a summary of reserved private IP address ranges:

IPv4 Private Address Ranges:

There are three main reserved private IP address ranges in IPv4:

Class A: 10.0.0.0 to 10.255.255.255 (10.0.0.0/8)
Class B: 172.16.0.0 to 172.31.255.255 (172.16.0.0/12)
Class C: 192.168.0.0 to 192.168.255.255 (192.168.0.0/16)

These addresses can be freely used within private networks and are not globally routable on the internet.

IPv6 Private Address Ranges:

In IPv6, the concept of private addresses is different. There are local-use address ranges that are reserved for private networks, but IPv6 design encourages the use of unique local addresses (ULA) that start with the prefix fc00::/7. These addresses are not meant to be globally routable.

Purpose:

Reserved private IP addresses are used to create private, isolated networks, such as home networks, corporate intranets, and local LANs. They offer a way to allocate IP addresses internally without the need for public, globally unique addresses.

Network Security:

Using private IP addresses helps improve network security. Devices with private IP addresses are typically not directly accessible from the public internet, reducing exposure to potential security threats.

NAT (Network Address Translation):

NAT is often used to map private IP addresses to a single public IP address for internet access. This allows multiple devices within a private network to share a single public IP address.

Network Scalability:

Private IP addresses allow for the creation of numerous local networks with overlapping address spaces. Network administrators can design and manage these networks independently.

Local DNS Resolution:

Private IP addresses can be resolved by local DNS servers, enabling efficient communication between devices on the same private network.

Address Conflicts:

Private IP address ranges are meant for internal use, so they should not conflict with public IP addresses. Using them for public internet services may result in addressing conflicts.