## 평가방법
- val , train 비슷한 범위에 속하는지
- val , train 감소하고 있는지
- val set < 0.5 

***
![image](https://github.com/user-attachments/assets/4b16f360-a64e-4ad8-8c49-6989bdf22824)
![image](https://github.com/user-attachments/assets/d500bc26-8965-4da0-8fae-6bd517c2603f)
![image](https://github.com/user-attachments/assets/9d6c7014-b853-4750-ba33-2342ce7a1f90)
![image](https://github.com/user-attachments/assets/d0cf8147-3360-4658-9452-fbfd65043421)
![image](https://github.com/user-attachments/assets/56adaf5b-6835-4234-a318-141fc913634c)

***


learning_rates = [5e-5, 3e-5] <br/>
batch_sizes = [4] <br/>
num_epochs_list = [3] <br/>
![image](https://github.com/user-attachments/assets/67b951ee-03fa-4403-b48d-e011760ee928) <br/>


***
learning_rates = [5e-5, 3e-5] <br/>
batch_sizes = [4] <br/>
num_epochs_list = [5] <br/>
![image](https://github.com/user-attachments/assets/9d75aab1-9fd4-4604-973e-b49520992f42) <br/>
![image](https://github.com/user-attachments/assets/0ee973b6-985f-423f-8828-51d706bc138e)
***
learning_rates = [5e-5, 3e-5] <br/>
batch_sizes = [8] <br/>
num_epochs_list = [3] <br/>
![image](https://github.com/user-attachments/assets/2d2c33d7-87e4-4a78-985c-e1f572ce834f)
***
learning_rates = [5e-5, 3e-5]
batch_sizes = [8]
num_epochs_list = [5]
![image](https://github.com/user-attachments/assets/db9c0c20-513d-4860-9b14-2a220b5bff3a)
***
lr=6e-05, batch_size=2, epochs=7 , linear warmup with decay
![image](https://github.com/user-attachments/assets/fbf36096-fa9e-4aeb-993a-24d00272216f) <br/>
🔹 Final Avg Train Loss for lr=6e-05, batch_size=2, epochs=7: 0.5268
🔹 Final Avg Val Loss for lr=6e-05, batch_size=2, epochs=7: 0.5470
***
lr=4e-05, batch_size=2, epochs=8 , linear warmup with decay
![image](https://github.com/user-attachments/assets/91b5cade-561c-4413-a493-c47ca531596b) <br/>
🔹 Final Avg Train Loss for lr=4e-05, batch_size=2, epochs=8: 0.5802
🔹 Final Avg Val Loss for lr=4e-05, batch_size=2, epochs=8: 0.5968
***
**learning_rates = 7e-05 ,**
**batch_sizes = 2 ,**
**num_epochs_list = 8 , linear warmup with decay**

