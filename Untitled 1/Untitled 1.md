        本节我们来对一些概念进行一些说明。

        先看这样一段话：

        每次FFT变换只能对有限长度的时域数据进行变换，而对于一个长时间采集的时域信号，通常截取成一帧一帧的数据块，例如一个10s的数据，取1s为一帧，无重叠，则该信号被截断为10帧。对每一段信号进行FFT分析，最后取平均结果就是这个过程的FFT分析。

        这里出现了两个名词：“重叠”和“截断”。这是什么意思呢？

        重叠是指在进行频谱估计的时候，相邻窗口之间重叠的样本比例。这个重叠的存在是必要的吗？

        在实际截断再拼接的过程中，可能会存在同一频率成分横跨在两个窗口中，重叠在一定程度上可以保留这些横跨窗口的频率成分。其次，窗口存在边缘效应，这会导致一定的估计误差，窗口函数在窗口边缘处衰减，因此信号在窗口边缘处的信息可能不准确，重叠在一定程度上可以减轻这种影响。最后，适当的重叠可以提高谱估计的分辨率，在频率变化较快的情况下也能很好的捕获信号特性，但较大的重叠会增加计算量，因为大量的样本被重复利用。

        对信号的截断分为周期截断和非周期截断。周期信号是指截断后的信号仍为周期信号，非周期信号是指截断后的信号不再是周期信号，尽管信号本身可能是周期信号。周期信号最典型的特征是起点和终点的幅值相同，显然这跟信号本身是不是周期信号无关，取决于截断的长度是否是信号周期的整数倍。

        来看一下不同截断周期对信号频谱图的影响。我们绘制一个周期为1s，采样率为100，幅值为2的正弦波。如下图所示。



        在上述情况下，我们以100的采样率采集300个点，即3个周期。进行截断的时候，分别截取[1:100],[15:188],[35,128]三段进行频谱分析，第一段为周期截断，后两段为非周期截断。得到的频谱分析图如下图所示。



        得到的频谱分析图与理论情况（一个在原始信号频率处的尖峰）存在出入，即出现了“频谱泄漏”。而在实际情况中，我们常常很难保证截断后的信号为周期信号，因此，“泄漏”不可避免，只能尽量降低。

代码贴在下面：

amplitude = 2;        
frequency = 1;        
sampling_rate = 100; 
total_points = 300;   
 
t = linspace(0, (total_points-1)/sampling_rate, total_points);
 
sinusoidal_signal = amplitude * sin(2 * pi * frequency * t);
 
fft_points = 128; 
 
segment1 = sinusoidal_signal(1:100);
spectrum1 = fft(segment1, fft_points);
magnitude1 = abs(spectrum1) / 100;
 
segment2 = sinusoidal_signal(15:188);
spectrum2 = fft(segment2, fft_points);
magnitude2 = abs(spectrum2) / 174; % 174 = 188-15+1
 
segment3 = sinusoidal_signal(35:128);
spectrum3 = fft(segment3, fft_points);
magnitude3 = abs(spectrum3) / 94; % 94 = 128-35+1
 
frequency_axis = linspace(0, sampling_rate/2, fft_points/2);
 
figure;
plot(frequency_axis, magnitude1(1:fft_points/2), 'DisplayName', '1:100');
hold on;
plot(frequency_axis, magnitude2(1:fft_points/2), 'DisplayName', '15:188');
plot(frequency_axis, magnitude3(1:fft_points/2), 'DisplayName', '35:128');
hold off;
 
title('FFT Spectrum of Segments');
xlabel('Frequency (Hz)');
ylabel('Magnitude');
legend;
grid on;
        好了，解释到这里，我们可以来进行窗函数的介绍了。FFT变换的要求是，信号要么从负无穷到正无穷 ，要么为周期信号。在实际应用中，我们几乎不可能采集到负无穷到正无穷的信号，所以我们只能考虑如何尽可能将有限时间内采集到的信号靠近周期信号。因此出现了窗函数。

        窗函数，顾名思义，我们想象自己置身于一个纯黑的房间，只有一扇窗户，外面连续不断地展示信号，而我们显然只能看到露出窗口的部分，为了让信号更好的满足傅里叶变换的需求，我们只能通过改变窗户的形状来改变肉眼所看到的信号状态。那么根据窗口的不同形式，我们就会看到不同形式的信号。

        而在实际处理中，我们只需要进行一个乘法，用图像来说明一下，窗口类型有很多种，大家可以根据需求自行选取，这里举三种窗口类型（矩形窗、汉宁窗、平顶窗）说明。

        首先绘制一个非整周期的正弦信号，类似信号截断，那么它显然不是一个周期信号，那么经过不同的窗口会变成什么样子呢？







        绘制出他们的频谱图。可以看出，“泄漏”依然存在，但是选择不同的窗，泄漏的程度不同。窗口没有好坏之分，需要根据原始信号本身的性质进行相应的选择。



amplitude = 2;          
frequency = 5;           
sampling_rate = 100;    
total_points = 200;      
window_length = total_points;
 
t = linspace(0, (total_points-1)/sampling_rate, total_points);
 
non_periodic_sine = amplitude * sin(2 * pi * frequency * t);
 
rectangular_window = rectwin(window_length);
 
hanning_window = hann(window_length);
 
flattop_window = flattopwin(window_length);
 
rectangular_windowed_signal = non_periodic_sine .* rectangular_window';
 
hanning_windowd_signal = non_periodic_sine .* hanning_window';
 
flattop_windowd_signal = non_periodic_sine .* flattop_window';
 
figure;
subplot(3,1,1);
plot(t, non_periodic_sine);
title('原信号');
xlabel('Time');
ylabel('Amplitude');
 
subplot(3,1,2);
plot(t, rectangular_window);
title('矩形窗');
xlabel('Time');
ylabel('Amplitude');
 
subplot(3,1,3);
plot(t, rectangular_windowed_signal);
title('通过矩形窗后的信号');
xlabel('Time');
ylabel('Amplitude');
 
figure;
subplot(3,1,1);
plot(t, non_periodic_sine);
title('原信号');
xlabel('Time');
ylabel('Amplitude');
 
subplot(3,1,2);
plot(t, hanning_window);
title('汉宁窗');
xlabel('Time');
ylabel('Amplitude');
 
subplot(3,1,3);
plot(t, hanning_windowd_signal);
title('通过汉宁窗后的信号');
xlabel('Time');
ylabel('Amplitude');
 
figure;
subplot(3,1,1);
plot(t, non_periodic_sine);
title('原信号');
xlabel('Time');
ylabel('Amplitude');
 
subplot(3,1,2);
plot(t, flattop_window);
title('平顶窗');
xlabel('Time');
ylabel('Amplitude');
 
subplot(3,1,3);
plot(t, flattop_windowd_signal);
title('通过平顶窗后的信号');
xlabel('Time');
ylabel('Amplitude');
 
rectangular_fft = abs(fft(rectangular_windowed_signal));
hanning_fft = abs(fft(hanning_windowd_signal));
flattop_fft = abs(fft(flattop_windowd_signal));
 
f = linspace(0, sampling_rate, total_points);
 
figure;
plot(f(1:total_points/2), rectangular_fft(1:total_points/2), 'LineWidth', 1.5);
hold on;
 
plot(f(1:total_points/2), hanning_fft(1:total_points/2), 'LineWidth', 1.5);
 
plot(f(1:total_points/2), flattop_fft(1:total_points/2), 'LineWidth', 1.5);
 
legend('矩形窗', '汉宁窗', '平顶窗');
 
title('三个窗口的频谱图');
xlabel('Frequency (Hz)');
ylabel('Amplitude');
————————————————

                            版权声明：本文为博主原创文章，遵循 CC 4.0 BY-SA 版权协议，转载请附上原文出处链接和本声明。
                        
原文链接：https://blog.csdn.net/weixin_51250501/article/details/135602886