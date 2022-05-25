> This is a page documenting the keypoints needed for the final presentation, which is yet to be completed during the implementation of our MD program for the analysis of trajectories.


### :bulb: Slide 1: Provide a motivation for your extension
- Benefits of the extensions:

A. Easy to integrate -- by simply adding the files we have in the folder `NewClassExtension`


---

### :triangular_ruler: Slide 2: Present the key equations of the implementation
- Issues encountered:

A. for the formula of cor_FFT, it was a bit confusing what should be plugged into the equation. Also the obtained result shall be normalize by dividing up all results by the C(0) entry at the end of the computation to make sure the first entry of the obtained correlation vector is 1.



---

### :computer: Slide 3: Briefly explain how you implemented the extension
- Possible restrictions of the implementation:


- Show results that demonstrate that the extension is correct.

A. The results are correct by comparing the VAC obtained using two different approaches, we can see that they match up pretty well

![image](https://user-images.githubusercontent.com/82619264/170290105-ca99cf2b-80c8-4646-ba55-2f3cf8076dbb.png)



