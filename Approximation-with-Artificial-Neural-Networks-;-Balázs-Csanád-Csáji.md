**[개요]**
이 논문은 Eötvös Loránd University Hungary 의 Balázs Csanád Csáji 라는 사람의 석사 졸업 논문입니다.
2001년에 써진 논문으로 석사생의 졸업 논문이기에 어려운 내용을 쉽게쉽게 써나가서 45쪽의 논문이지만
쉽게 이해할 수 있습니다. 
하지만 neural network를 통한 approximation 이라는 충분히 가치를 가지는 주제에 대해 다루고 있습니다.

**[Preface]**
우선적으로 이 논문에서는 1 hidden layer 를 가진 feed-forward neural network를 다룹니다. 이는 1 hidden layer 를 가진 multi-layer perceptron과도 동일한 의미를 가집니다.

이미 1960년도부터 one hidden layer를 가진 multi-layer neural network 가 임이의 n 개의 real variables 로 구성된 continuous function에 approximate(근사)가 가능하다는 연구가 이루어지고 있었습니다. 대표적으로 Cybenko (1989), Halbert White (1990) and Kurt Hornik (1991) 의 연구가 있습니다. 하지만 이 연구들에는 다음과 같은 한계점들이 있었습니다.

1. hidden layer에 몇 개의 neuron들이 존재해야 하는거에 대한 언급이 없었습니다.
2. 논문에서 제시하는 neuron 수에서 주어지는 근사 과정의 error 값에 대한 고찰이 존재하지 않았습니다.

그래서, 이 논문의 저자는 neuron 갯수에 대한 고찰과 함께 feed-forward neural network를 통해서 universal approximation theorem을 입증하고자 하였습니다. 즉, real number 상의 n 차원 vector space에서 정의되는 모든 continuous function은 one hidden layer neural network로 근사가 가능하다는 것을 주장합니다.

