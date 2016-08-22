## min-max-average
### one word layer
<pre>
INFO:root:Valid 74.6905, Test 75.3207
WARNING:root:Early Stop!
INFO:root:Seen 490924 samples
INFO:root:Train 76.0622, Valid 75.9385, Test 76.4838
INFO:root:Saving to lstm_model.npz...
INFO:root:The code run for 8 epochs, with 674.013746 sec/epochs
INFO:root:Training took 5392.1s
</pre>
### two word layers
<pre>
INFO:root:Valid 71.3409, Test 71.3024
WARNING:root:Early Stop!
INFO:root:Seen 140196 samples
INFO:root:Train 77.9007, Valid 77.9603, Test 77.7367
INFO:root:Saving to lstm_model.npz...
INFO:root:The code run for 4 epochs, with 808.408228 sec/epochs
INFO:root:Training took 3233.6s
</pre>
## two word layers, one character layer
<pre>
INFO:root:Valid 73.1330, Test 73.3390
WARNING:root:Early Stop!
INFO:root:Seen 28392 samples
INFO:root:Train 79.3889, Valid 80.3764, Test 79.6236
INFO:root:Saving to lstm_model.npz...
INFO:root:The code run for 7 epochs, with 8204.659332 sec/epochs
INFO:root:Training took 57432.6s
</pre>

# 1 word layer, 1 letter layers, standard hyper-parameters

<pre>
INFO:root:Valid 78.9886, Test 78.9248
WARNING:root:Early Stop!
INFO:root:Seen 53592 samples
INFO:root:Train 79.8442, Valid 79.4679, Test 79.2992
INFO:root:Saving to lstm_model.npz...
INFO:root:The code run for 7 epochs, with 8050.723540 sec/epochs
INFO:root:Training took 56355.1s
</pre>