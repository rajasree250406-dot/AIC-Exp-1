# 1.Design-implement-and-simulation-of-Inverting-noninverting-and-Differential-amplifier

**AIM:**
To design , implement and simulate  an inverting, non- inverting and differential amplifiers

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K	2
7.	Connecting wires and probes	As required	
8.  LT SPICE software

**THEORY:**
Op-amp in open-loop configuration has a very few application because of its enormous open-loop gain. Controlled gain can be can be achieved by taking a part of output signal to the input with the help of feedback. This is called as Closed- Loop Configuration. The three basic types of closed-loop amplifier configuration are:
1.	Inverting amplifier.
2.	Non-inverting amplifier.
3.	Differential amplifier.
The entire configuration can be operated with either AC or DC input.

**INVERTING AMPLIFIER:**
This is the most widely used op-amp. Here, the output voltage Vo is feedback to the inverting input terminal through the Rf – R1 network. The negative sign in gain indicates the phase shift of 180ο.
The circuit closed-loop voltage gain is Avcl= -RF / R1

**NON - INVERTING AMPLIFIER:**
If signal is applied to the non-inverting input terminal of op-amp without inverting the input signal such a circuit is called non-inverting amplifier. Here the output is feedback to the inverting input terminal. The phase shift of input signal does not occur in non-inverting terminal.
The circuit closed-loop voltage gain is ACL = 1 + ( RF / R1)

**DIFFERENTIAL AMPLIFIER**
A circuit that amplifies that amplifies the difference between two input signals is called as differential amplifier. It is useful in instrumentation amplifier. If the two input signals are the same, the output should be zero. Differential amplifier with a single op-amp has the exact gain of an inverting amplifier and it is given as
𝐴	= 	𝑉𝑜/(V2-V1) = −𝑅𝑓/R1

**DESIGN:**

**Inverting amplifier:**
    Gain is     A = -Rf/R1
        Take  A = 10
        Rf =10 R1
        Choose R1 = 1kΩ, Rf=10kΩ
        
**Non inverting amplifier:**
    Gain is    A = 1+ Rf/R1
      Take A = 2
      Rf = R1
      Choose Rf = 10kΩ, R1=10kΩ
      
**Differential amplifier**
  Gain is 𝐴=	𝑉𝑜/(𝑉1− V2)= − 𝑅𝑓/𝑅1
Take  A = 10
 Rf =10 R1
Choose R1 = 1kΩ, Rf=10kΩ

**PROCEDURE:**
**Inverting and Non-inverting amplifier:**
1.	Select R1 as a constant value and choose a value of Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Apply the constant amplitude input voltage to the circuit.
4.	Measure the output voltage amplitude for different value of V1 from DSO.
5.	Calculate the practical Voltage for different value of V1& compare it with theoretical output.
6.	Practical gain & theoretical voltage should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
   
** Differential amplifier:**
1.	Select the value of R1, R2, R3 & Rf such that R1=R2 and R3=Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Provide constant input voltage Vin1 to Non-inverting terminal of op-amp through R1 & constant input voltage Vin2 to inverting terminal of op-amp through R2.
4.	Measure the output voltage using DSO.
5.	Calculate the theoretical Vo and compare it with practical Vo.
6.	Practical output & theoretical calculation should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
 
**PIN DIAGRAM:**
<img width="1600" height="908" alt="WhatsApp Image 2026-11-29 at 9 20 31 AM" src="https://github.com/user-attachments/assets/d97fb93b-79c5-483c-9d39-ad0c84ef3797" />


**INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
  <img width="1600" height="1061" alt="WhatsApp Image 2026-11-29 at 9 20 31 AM (1)" src="https://github.com/user-attachments/assets/2cfeba4a-5daa-43f0-a139-2cc170b56df8" />



  **MODEL GRAPH:**
  <img width="1536" height="1182" alt="WhatsApp Image 2026-11-29 at 9 20 31 AM (3)" src="https://github.com/user-attachments/assets/087a5fe0-06bd-40a3-82fc-0e0896c985dc" />



  **TABULATION:**
  <img width="1600" height="1082" alt="WhatsApp Image 2026-11-29 at 9 20 31 AM" src="https://github.com/user-attachments/assets/83e0c922-15ff-4ff0-ad5b-5ce254f9229a" />

 


**MODEL CALCULATION:**
<img width="1142" height="1600" alt="WhatsApp Image 2026-11-29 at 9 20 35 AM" src="https://github.com/user-attachments/assets/36cc24a5-bc0f-4afd-a065-9bb3ebab29c5" />


**NON INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
  <img width="1536" height="876" alt="WhatsApp Image 2026-11-29 at 9 20 32 AM" src="https://github.com/user-attachments/assets/ad4b9799-cbe7-4749-86c1-315b155b6993" />



  **MODEL GRAPH:**
  <img width="1600" height="1578" alt="WhatsApp Image 2026-11-29 at 9 20 32 AM (1)" src="https://github.com/user-attachments/assets/8c7bdc00-ab50-412d-b4a0-e00c1b943983" />



  **TABULATION:**
  <img width="1600" height="912" alt="WhatsApp Image 2026-11-29 at 9 20 32 AM" src="https://github.com/user-attachments/assets/93e3e1b0-065a-4392-b079-3149358b8b31" />



  **DIFFERENTIAL AMPLIFIER:**
  **CIRCUIT DIAGRAM**
  <img width="1600" height="1007" alt="WhatsApp Image 2026-11-29 at 9 20 33 AM" src="https://github.com/user-attachments/assets/0e89592d-a043-4efb-a1bb-9118f9333188" />



  **MODEL GRAPH:**
  <img width="1303" height="1600" alt="WhatsApp Image 2026-11-29 at 9 20 33 AM (1)" src="https://github.com/user-attachments/assets/34dc1ba4-8433-4ebe-942b-d2277bffe955" />



  **TABULATION:**
  <img width="1600" height="955" alt="WhatsApp Image 2026-11-29 at 9 20 34 AM" src="https://github.com/user-attachments/assets/722d3f65-693b-49fb-bf27-0a36bae83eb7" />


**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
  <img width="1275" height="1650" alt="inverting amplifier cd_page-0001" src="https://github.com/user-attachments/assets/c9a23d7b-9610-4fe8-bbb7-410fa24d0d0b" />

  
  <img width="1275" height="1650" alt="inverting amplifier input and output_page-0001" src="https://github.com/user-attachments/assets/f04abd6a-82d5-495e-85b7-48df44fb1f58" />

<img width="1275" height="1650" alt="non inverting amplifier cd_page-0001" src="https://github.com/user-attachments/assets/0b0d6c8e-a09d-4945-a4cc-8ba93a4a156d" />

<img width="1275" height="1650" alt="non inverting amplifier o and p_page-0001" src="https://github.com/user-attachments/assets/70e4f594-6820-4f06-8a65-f66cfe6fc8ac" />

<img width="1275" height="1650" alt="differential amplifier cd_page-0001" src="https://github.com/user-attachments/assets/b1a192fb-5204-4035-ab98-f010e02d56fa" />

<img width="720" height="966" alt="WhatsApp Image 2026-11-01 at 6 51 32 PM" src="https://github.com/user-attachments/assets/58440564-7a3e-49f2-940b-39f8e69cde39" />


  

**RESULT:**
Thus the Inverting, Non-Inverting and Differential Amplifiers are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
