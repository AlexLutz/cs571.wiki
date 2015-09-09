
# AdaGrad Results
with average: 94.63%
without average: 95.34%

AdaGrad is better than perceptron without average because it takes into consideration the amount of use for each feature and weighs accordingly.  This means that it does not need to be averaged in order to avoid overfitting since features that are more common are weighed less.  Averaging this is somewhat counterintuitive since it takes this weighted amount and then averages it, almost undoing the feature frequency step and causing the results to appear more like the non-averaged perceptron.

# Perceptron Results
with average: 95.37%
without average: 94.74%

Averaging within perceptrons helps to avoid overfitting the data which can explain why the averaged perceptron had a higher accuracy than its non-averaged counterpart.  For why it has a higher accuracy than the perceptron, I can only guess that it is because each feature needed to be weighed equally instead of weighing the less used features more.

As it can be seen, The highest result was from the averaged perceptron although the non-averaged AdaGrad was quite close in percentage.  