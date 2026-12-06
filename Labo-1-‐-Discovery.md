# Labo 1 - Discovery

## Hardware of machines : 

fwns1201 : 

<img width="591" height="286" alt="image" src="https://github.com/user-attachments/assets/e6a4f8c9-818d-411f-9a63-cf6d1ef1d952" />

hyps1201 : 

<img width="608" height="358" alt="image" src="https://github.com/user-attachments/assets/007a32cc-fcac-4e44-8b2b-3c14a280180f" />

hyps1202 : 

<img width="603" height="358" alt="image" src="https://github.com/user-attachments/assets/1a5b35bb-40cd-460d-b13a-06edbbf1d530" />

## Configuration de fwns1201

Mac address of interface attached to stuWan : BC:24:11:E4:2E:10,bridge

Mac address of interface attached to stuMgm : BC:24:11:BD:66:F0,bridge

The wan interface is configured with the static IP address 172.31.90.12/24

Its gateway and DNS server are 172.31.90.254

Then we have installed the OS and the machine restarted.

The interfaces WAN, LAN and OPT1 have been assigned respectively to vtnet0, vtnet1 and vtnet2

<img width="670" height="141" alt="image" src="https://github.com/user-attachments/assets/42425528-5758-4cdc-8845-55f5329e7a4b" />

Now, we are going to give each interface an IPv4 address :

WAN : 172.31.90.12/24 and the default gateway is 172.31.90.254

LAN : 172.31.80.212/24

I now have access to pfsense with my IPv4 LAN address on my browser : 

<img width="947" height="599" alt="image" src="https://github.com/user-attachments/assets/53fe84fb-9609-46ad-b4fd-0efc32523007" />

This interface is the management interface of pfsense

## Configuration pfsense

1. Creation of the interface VLAN 120 : 

<img width="462" height="328" alt="image" src="https://github.com/user-attachments/assets/7a28b79a-18c7-4d89-8ba9-4f203bd0d306" />

2. Assignment of an address to the OPT2 interface : 10.12.0.254/24

3. Creation of an access rule any/any on the interface OPT2 : 

<img width="945" height="158" alt="image" src="https://github.com/user-attachments/assets/5fd2a34e-0207-4219-8aef-60eb7d37ea52" />
 
4. Addition of a DHCP server on OPT2 : 

<img width="932" height="705" alt="image" src="https://github.com/user-attachments/assets/85d83cac-8ba7-465d-a244-3cdca242d057" />

## Creation of the first VM

<img width="695" height="449" alt="image" src="https://github.com/user-attachments/assets/5da17db4-4106-4c33-8943-984f2270a5d3" />

## Validation VM

<img width="814" height="196" alt="image" src="https://github.com/user-attachments/assets/c3a809a5-47fe-4f3e-99ec-97c91535ecc5" />

The VM has an IP address on VLAN 120 (network 10.12.0.0/24) : 10.12.0.50

It has access to the Internet

<img width="826" height="152" alt="image" src="https://github.com/user-attachments/assets/389ac8ce-2654-4b65-b1a2-14d5c4224896" />






