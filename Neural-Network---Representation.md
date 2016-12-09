Neural Network (NN) là giải pháp thay thế cho logistic để giải quyết các bài toán phân lớp không tuyến tính.
Mục đích, tự động học ra hàm phân lớp, có thể không phải làm đa thức.

NN là mô phỏng hoạt động của neuron thần kinh trong não, mỗi neuron có một số input và 1 output. Mỗi neuron thực hiện một activate function.

Một số activate function hay dùng:

1. Hàm logistics

$h(x)=\frac{1}{1+e^{-x}}$

2. Hàm RecLU
3. Hàm tanh
4. Hàm softplus

Trong NN, đầu ra của 1 lớp là đầu vào của lớp tiếp theo.

Người ta đã chứng minh được rằng một NN có thể xấp xỉ được một hàm bất kỳ, hoặc phân bố của một dữ liệu bất kỳ. (Tham khảo: http://neuralnetworksanddeeplearning.com/chap4.html), bằng cách thay đổi số lớp ẩn và số nút trong 1 lớp ẩn.

Phân nhiều lớp: dùng nhiều node ở tầng output, mỗi node ứng với một class.

