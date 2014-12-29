1. frame是相对于父view参照系(是父view而不是父viewController)的，bounds是本地参照系，改frame的时候center和bounds联动，但改bounds的时候center不动。

2. 当程序第一次调用self.view的时候，viewDidLoad方法就会被执行，而不一定非要等到init之后willAppear之前。

3. 