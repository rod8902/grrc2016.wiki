https://www.quora.com/Whats-the-C-coding-for-a-low-pass-filter

void lowPassFrequency(double* input, double* output, int points)<br/>
{<br/>
    double RC = 1.0/(CUTOFF*2*3.14); <br/>
    double dt = 1.0/SAMPLE_RATE; <br/>
    double alpha = dt/(RC+dt);<br/>
    output[0] = input[0]<br/>
    for(int i = 1; i < points; ++i)<br/>
    { <br/>
        output[i] = output[i-1] + (alpha*(input[i] - output[i-1]));<br/>
    }<br/>
}    <br/>