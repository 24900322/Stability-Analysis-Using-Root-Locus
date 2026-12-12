# Stability Analysis using Root Locus
## Aim:
To analyse the stability of the system having open loop transfer function, G(S)=K/(S(S+2)(S+5)) using root locus and verify it using MATLAB. 
## Apparatus Required:
Computer with MATLAB software

## Theory:
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/67c8f889-573a-4a14-9cbe-a56c5d7783f1" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/3d23e346-9617-4bb8-b386-a6e527d442ad" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/bfb8a2f4-6ea4-4553-8b97-4711dc4aa7e9" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/442a7fc6-eb39-44c0-8b39-f4dc376270b6" />

## Procedure:
	Open MATLAB software
	Open a new script file.
	Type the program.
	Save and Execute the program.
	Click on the crossing point of the root locus to find the value of K and poles at the crossing point.
	From the value of K, analyse the stability.

## Program: 
```
num=[1];
den=[1 7 10 0];
sys=tf(num,den);
rlocus(sys);
[k,poles]=rlocfind(sys)
```
## Output:
<img width="1916" height="980" alt="image" src="https://github.com/user-attachments/assets/b23b9470-5a70-4ba1-82a1-704bc92361fe" />
<img width="531" height="455" alt="image" src="https://github.com/user-attachments/assets/5289bac7-0e09-4ac0-8ca6-04a55cc3eb8e" />

## Result:
Thus the root locus for the given transfer function was drawn and verified using MATLAB. The conditions for stability is 0 < k < 71.7290
