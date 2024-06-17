The logit transforms the response with the formula log (p / (1-p)) and transforms the dose with a log.

The formula applied in this logit variation takes into account a blank:<br>
Log ((response - blank) / (Bmax - response)) = logit.

The maximum response (Bmax) is when the dose has become infinite.<br>
The responses are logit transformed and the doses with a log. <br>
A linear regression is calculated on the transformed data pairs.<br> 
The concentration is calculated with these regression parameters and the calculated Bmax. <br>

Concentration = Exp ((logit (response) - intercept) / slope) * Dilution

If the spline regression option is chosen, straight line segments are drawn between the averages of a response per dose

![image](https://github.com/ednieuw/ELISA-logit-regression/assets/12166816/2e78fe19-f3cd-4b69-ae7f-d1ccc10229fc)
