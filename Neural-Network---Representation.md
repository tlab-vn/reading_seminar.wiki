Neural Network (NN) là giải pháp thay thế cho logistic để giải quyết các bài toán phân lớp không tuyến tính.
Mục đích, tự động học ra hàm phân lớp, có thể không phải làm đa thức.

NN là mô phỏng hoạt động của neuron thần kinh trong não, mỗi neuron có một số input và 1 output.

Logistic unit: Mỗi neural thực hiện 1 hàm logistic.

Một số activate function hay dùng:

1. Hàm logistics

$h(x)=\frac{1}{1+e^{-x}}$

2. Hàm RecLU
3. Hàm tanh
4. Hàm softplus

Người ta đã chứng minh được rằng một NN có thể xấp xỉ được một hàm bất kỳ. (Tham khảo: http://neuralnetworksanddeeplearning.com/chap4.html).

