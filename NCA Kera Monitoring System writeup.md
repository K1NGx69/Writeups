
Use the Kera Monitoring System to monitor system health.

Author: @RezyDev

- Your goal is to perform an Account Takeover (ATO) of the user admin.

- /console is rabbithole. Do not invest time there. No luck over there.

Cookie is ECB Encrypted.

### step 1: check the system page

![[Screenshot_20260417_150946.png]]


### Step 2: Open burpsuite and check for http history 
- Here we have to check what are the pages opening and what are the specific codes out there.
- We created an account and got into the system with a user named hello and pass also as hello and check the burp history 
![[Screenshot_20260417_151317.png]]
### Burp image 
![[Screenshot_20260417_151503 1.png]]

### Now check through all the file system and got the register page with the authentication cookie which is authenticating the users into the system. 
- Now we will have to get the authentication cookie which is encrypted in the format ECB 
### ECB format: 
```
echo "sdbabxzIL2aNypoPu7BAbA==" | base64 -d | hexdump -C         
00000000  b1 d6 da 6f 1c c8 2f 66  8d ca 9a 0f bb b0 40 6c  |...o../f......@l|
00000010

```
This is the specific format in which the cookie is encryped and now we will have to mark down the changes when we create new users with different and same credentials. 

![[Screenshot_20260417_152526.png]]

![[Screenshot_20260417_152555.png]]

- Here we can notice that the two cookies have same values after a certain change so we can get that it is the password which we kept same at the time of register so the only thing that changes is the login address 

***The ECB encryption has a special feature in where we can skip a specific encrypted point to get the access. 

- The format shall be now: ECB(USERNAME + DIVIDER + PASSWORD).

### Now we will have to get the encrypted admin username to get the access into the system.We can do that using the Burp Suite Decoder.

Before that we need another token containing the admin word but that also should be like 12345678 as there at 8 Bytes so this will make us easier to remove the numbers to get the admin. 

![[Screenshot_20260417_153518.png]]

- This is the cookie auth we got after we did the decoding and remove the 12345678. 

![[Screenshot_20260417_153700.png]]

This is the admin pannel we got after the auth got verified so now we need to go to browser and get the access through inspect tab and change the value of cookies to get the authentication. 

![[Screenshot_20260417_153909.png]]

we got into the admin pannel and there is a diagnostic terminal where there are a lot of restrictions we don't have any find command or anything to get into it so we will have to use the built in command to do this I will use command echo to do everything

```
echo * # To view all the files of the directory
```
```
echo /* #To check the root directory.
```
```
echo "$(</flag.txt)" 
```

- Here there is flag but when we give the command it gives empty output means there is a meachanism which is hiding the flag. 
- Now we will have to encode the flag into base64 to see the flag 

```
base64 /flag.txt | base64 -d
```
![[Screenshot_20260417_154827.png]]


***We solved the machine to get the flag *** 