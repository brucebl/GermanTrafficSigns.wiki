Convolutional neural network using Tensorflow to recognize German traffic signs.

![](https://github.com/brucebl/GermanTrafficSigns/blob/main/ExampleImages.png)

![](https://github.com/brucebl/GermanTrafficSigns/blob/main/DatasetClassCoverage.png)

 Layer (type)                Output Shape              Param #   
=================================================================
 input_1 (InputLayer)        [(None, 64, 64, 3)]       0         
                                                                 
 sequential (Sequential)     (None, 64, 64, 3)         0         
                                                                 
 rescaling (Rescaling)       (None, 64, 64, 3)         0         
                                                                 
 conv2d (Conv2D)             (None, 64, 64, 64)        4864      
                                                                 
 batch_normalization (BatchN  (None, 64, 64, 64)       256       
 ormalization)                                                   
                                                                 
 activation (Activation)     (None, 64, 64, 64)        0         
                                                                 
 max_pooling2d (MaxPooling2D  (None, 32, 32, 64)       0         
 )                                                               
                                                                 
 conv2d_1 (Conv2D)           (None, 32, 32, 128)       73856     
                                                                 
 batch_normalization_1 (Batc  (None, 32, 32, 128)      512       
 hNormalization)                                                 
                                                                 
 activation_1 (Activation)   (None, 32, 32, 128)       0         
                                                                 
 max_pooling2d_1 (MaxPooling  (None, 16, 16, 128)      0         
 2D)                                                             
                                                                 
 flatten (Flatten)           (None, 32768)             0         
                                                                 
 dense (Dense)               (None, 128)               4194432   
                                                                 
 batch_normalization_2 (Batc  (None, 128)              512       
 hNormalization)                                                 
                                                                 
 dense_1 (Dense)             (None, 43)                5547      
=================================================================
Total params: 4,279,979
Trainable params: 4,279,339
Non-trainable params: 640hhjkhbglglzdf

![](https://github.com/brucebl/GermanTrafficSigns/blob/main/TrainingGraph.png)
![](https://github.com/brucebl/GermanTrafficSigns/blob/main/LossGraph.png)
![](https://github.com/brucebl/GermanTrafficSigns/blob/main/Predicted.png)