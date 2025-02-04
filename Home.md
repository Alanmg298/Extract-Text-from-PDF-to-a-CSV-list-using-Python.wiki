### Welcome to the Extract Text from PDF to a CSV list using Python wiki!

1. Firts let's use the proper libraries 
![image](https://github.com/user-attachments/assets/b0f49c4b-66b2-4135-a901-c75d82763c94)

2. I'll be reading the file with PdfReader and len to know how many pages does this file have
 
![image](https://github.com/user-attachments/assets/4fa10447-fc69-49c5-8f87-753fd7abb59e)

> Now let's try to retrieve the first page of the file (this step is optional)
> ![image](https://github.com/user-attachments/assets/aa9abeba-69c0-4768-a706-bf4063ea8f88)

3. Retrieving all text from the PDF (notice the loop i to extract all pages)
![image](https://github.com/user-attachments/assets/c2fa054d-e3e5-4be2-911f-7713cabcb725)

4. Setting the text into a Dataframe (hardly recommend this step before manipulation since it is easier to handle a DF)
![image](https://github.com/user-attachments/assets/c61212d0-e8da-48b4-84ac-b51cf15e58b8)

5. WAIT! WE ARE NOT DONE YET!. I know for sure that this DF needs to be cleaned, the first 4 rows and the last 2 does NOT contain a company name
I'll be using inplace=True to modify the original DataFrame

![image](https://github.com/user-attachments/assets/66b3b23e-030d-49a4-8aca-5dc7296a671a)


6. Finally save it as CSV :) (you can skip the last print if you want to)
![image](https://github.com/user-attachments/assets/1d481cc6-c48a-43dd-81c4-8fce14b6ace6)

# Final output 
# From this... 
![image](https://github.com/user-attachments/assets/45163ce0-7085-478f-b03d-07733fb4b1cf)
# To this... 
![image](https://github.com/user-attachments/assets/10888fba-56f3-47f4-a8cc-d9bd6f67e2ee)
