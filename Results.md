
Results based on GuessWhat! tf-code and their Dataset pre-processing.

Oracle Classification Error (Lower Better !!!)  (12/09/17)

| Model       | #Epoch | Question      | Question + Category + Spatial  |   
|:-----------:|:------:| :-----------: | :---------------------------:  |                          
| Train Error | 1 | 0.4397 | 0.3160  |
| Val Error   | 1  | 0.4267 | 0.2685  |
| Train Error |5 | 0.4125 | 0.2129  |
| Val Error |5 | 0.4233 | 0.2193  |
| Train Error | 10| 0.4025 | 0.1897  |
| Val Error | 10| 0.4254 | 0.2125  |
| Train Error |20 | 0.3850 | 0.1580  |
| Val Error |20 | 0.4232 | 0.2123  |
| Test Error |20 | 0.4185 | 0.2132  |

Oracle Classification Loss (hmm Lower Better !!! ) (12/09/17)

| Model       | #Epoch | Question      | Question + Category + Spatial  |
|:-----------:|:------:| :-----------: | :---------------------------:  |
| Train Loss | 1 | 0.2485 | 0.3160  |
| Val Loss   | 1  | 0.2442 | 0.1698  |
| Train Loss | 5| 0.2398 | 0.1489  |
| Val Loss |5 | 0.2425 | 0.1565  |
| Train Loss |10 | 0.2358 | 0.1389  |
| Val Loss |10 | 0.2445 | 0.1551  |
| Train Loss |20 | 0.2276 | 0.1193  |
| Val Loss |20 | 0.2543 | 0.1661  |
| Test Loss |20 | 0.2458 | 0.1568  |


Results from our pytorch implementation

Learning Rate, lr =0.001
Oracle Classification Accuracy (Higher Better !!!)  (13/09/17) 

| Model       | #Epoch | Question + Category + Spatial  |   
|:-----------:|:------:|  :---------------------------:  |                          
| Train  | 1 |71.34  |
| Val    | 1  | 75.87  |
| Train  |2 | 77.05430  |
| Val  |2 | 77.41  |
| Train |5 | **81.07**  |
| Val |5 | **78.423**  |

Oracle Classification Loss (13/09/17)

| Model       | #Epoch | Question + Category + Spatial  |   
|:-----------:|:------:|  :---------------------------:  |                          
| Train  | 1 |0.55870  |
| Val    | 1  | 0.500  |
| Train  |2 | 0.486  |
| Val  |2 | 0.48017  |
| Train |5 | **0.42215**  |
| Val |5 | **0.48087**  |

Same results were found with dropout=0.3 and logs can be found here.
1. Without dropout: [https://github.com/raquel-github/ivd/blob/master/Oracle%20Logs/LSTM%2BSpatial%2BCateg.txt](https://github.com/raquel-github/ivd/blob/master/Oracle%20Logs/LSTM%2BSpatial%2BCateg.txt)
2. With dropout: [https://github.com/raquel-github/ivd/blob/master/Oracle%20Logs/LSTM(dropout)%2BSpatial%2BCateg.txt](https://github.com/raquel-github/ivd/blob/master/Oracle%20Logs/LSTM(dropout)%2BSpatial%2BCateg.txt)


Learning Rate, lr =0.001

LSTM dropout = 0.5

Oracle Classification Accuracy (Higher Better !!!)  (17/09/17) 

| Model       | #Epoch | Question + Category + Spatial  |   
|:-----------:|:------:|  :---------------------------:  |                          
| Train  | 1 |71.578  |
| Val    | 1  | 76.110  |
| Train  |4 | 80.080  |
| Val  |4 | 78.400  |
| Train |5 | **81.146**  |
| Val |5 | **78.536**  |

Oracle Classification Loss (17/09/17)

| Model       | #Epoch | Question + Category + Spatial  |   
|:-----------:|:------:|  :---------------------------:  |                          
| Train  | 1 |0.55594  |
| Val    | 1  | 0.50066  |
| Train  |2 | 0.44072  |
| Val  |2 | 0.47507  |
| Train |5 | **0.42192**  |
| Val |5 | **0.47871**  |