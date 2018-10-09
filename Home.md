Welcome to the MRMD2.0 wiki!
###### 下面以20维的数据集（20.csv）为例，终端输入：
   `python mrmd2.0.py -i 20.csv -s 2 -e 18 -l 3 -o accuracy_f1.csv -c deimensionReduction_dataset.csv`   
###### 终端可能会显示  
[2018-09-17 21:42:36,056]: ---mrmd 2.0 start----  
[2018-09-17 21:42:36,058]: ANOVA start...  
[2018-09-17 21:42:36,403]: ANOVA end.  
[2018-09-17 21:42:36,403]: mic start...  
[2018-09-17 21:43:11,095]: mic end.  
[2018-09-17 21:43:11,096]: mrmd start  
[2018-09-17 21:43:17,827]: mrmd end.  
[2018-09-17 21:43:17,828]: mRMR start...  
[2018-09-17 21:43:20,180]: mRMR end.  
[2018-09-17 21:43:20,180]: lasso start...  
[2018-09-17 21:43:20,852]: lasso end.  
[2018-09-17 21:43:20,853]: rank start ...  
[2018-09-17 21:43:20,855]: The final  rank is  
[2018-09-17 21:43:20,855]: attribute12 : 0.0685  
[2018-09-17 21:43:20,855]: attribute14 : 0.0662  
[2018-09-17 21:43:20,855]: attribute7 : 0.0659  
[2018-09-17 21:43:20,855]: attribute19 : 0.0616  
[2018-09-17 21:43:20,856]: attribute18 : 0.0568  
[2018-09-17 21:43:20,856]: attribute17 : 0.0536  
[2018-09-17 21:43:20,856]: attribute9 : 0.0524  
[2018-09-17 21:43:20,856]: attribute1 : 0.0511  
[2018-09-17 21:43:20,856]: attribute10 : 0.0506  
[2018-09-17 21:43:20,856]: attribute2 : 0.0499  
[2018-09-17 21:43:20,856]: attribute16 : 0.0478  
[2018-09-17 21:43:20,856]: attribute20 : 0.0473  
[2018-09-17 21:43:20,856]: attribute8 : 0.0467  
[2018-09-17 21:43:20,856]: attribute13 : 0.0457  
[2018-09-17 21:43:20,856]: attribute5 : 0.0450  
[2018-09-17 21:43:20,856]: attribute3 : 0.0444  
[2018-09-17 21:43:20,856]: attribute15 : 0.0429  
[2018-09-17 21:43:20,856]: attribute4 : 0.0421  
[2018-09-17 21:43:20,856]: attribute6 : 0.0319  
[2018-09-17 21:43:20,856]: attribute11 : 0.0297  
[2018-09-17 21:43:20,856]: feature_rank end  
[2018-09-17 21:43:20,935]: Start dimension reduction ...  
[2018-09-17 21:43:39,414]: length=1 accuarcy=0.5486 f1=0.5496  
[2018-09-17 21:44:00,538]: length=4 accuarcy=0.6276 f1=0.6241  
[2018-09-17 21:44:20,332]: length=7 accuarcy=0.7059 f1=0.7036  
[2018-09-17 21:44:46,249]: length=10 accuarcy=0.7251 f1=0.7231  
[2018-09-17 21:45:12,776]: length=13 accuarcy=0.7436 f1=0.7418  
[2018-09-17 21:45:45,475]: length=16 accuarcy=0.7538 f1=0.7520  
[2018-09-17 21:46:17,792]: length=17 accuarcy=0.7610 f1=0.7594  
[2018-09-17 21:46:17,792]: ----------  
[2018-09-17 21:46:17,792]: the max acc = 0.7610  
[2018-09-17 21:46:17,793]: ['attribute14' 'attribute7' 'attribute19' 'attribute18' 'attribute17'  
 'attribute9' 'attribute1' 'attribute10' 'attribute2' 'attribute16'  
 'attribute20' 'attribute8' 'attribute13' 'attribute5' 'attribute3'  
 'attribute15' 'attribute4'],length = 17    
[2018-09-17 21:46:17,793]: -----------     
[2018-09-17 21:46:31,786]: ***confusion matrix***      
[2018-09-17 21:46:31,787]:                      pos_class      neg_class          
[2018-09-17 21:46:31,787]: pos_class      TP:4729           FN:2172           
[2018-09-17 21:46:31,787]: neg_class      FP:1479           TN:6896           
[2018-09-17 21:46:31,793]: accuarcy = 0.7609976433621367     
[2018-09-17 21:46:31,803]: precision =0.761055829780167     
[2018-09-17 21:46:31,807]: recall =0.7609976433621367  
[2018-09-17 21:46:31,810]: f1 =0.759427990613314   
[2018-09-17 21:46:31,823]: roc area = 0.7543329952180844  
[2018-09-17 21:46:32,406]: ----------  
[2018-09-17 21:46:32,406]: The content output by the terminal has been saved in the  E:\npython\PR_Fsort/Logs/201809172142.log.  
[2018-09-17 21:46:32,406]: accuracy and f1 score have been saved in the accuracy_f1.csv.  
[2018-09-17 21:46:32,406]: reduced dimensional data set has been saved in the deimensionReduction_dataset.csv.  
[2018-09-17 21:46:32,406]: ---mrmd 2.0 end---  
***
# 说明  
程序首先会根据得分的多少选择特征序列  
1. 本例中，就按照下列顺序排序  
[2018-09-17 21:43:20,855]: attribute12 : 0.0685   
[2018-09-17 21:43:20,855]: attribute14 : 0.0662  
[2018-09-17 21:43:20,855]: attribute7 : 0.0659  
[2018-09-17 21:43:20,855]: attribute19 : 0.0616  
[2018-09-17 21:43:20,856]: attribute18 : 0.0568  
[2018-09-17 21:43:20,856]: attribute17 : 0.0536  
[2018-09-17 21:43:20,856]: attribute9 : 0.0524  
[2018-09-17 21:43:20,856]: attribute1 : 0.0511  
[2018-09-17 21:43:20,856]: attribute10 : 0.0506  
[2018-09-17 21:43:20,856]: attribute2 : 0.0499  
[2018-09-17 21:43:20,856]: attribute16 : 0.0478  
[2018-09-17 21:43:20,856]: attribute20 : 0.0473  
[2018-09-17 21:43:20,856]: attribute8 : 0.0467  
[2018-09-17 21:43:20,856]: attribute13 : 0.0457  
[2018-09-17 21:43:20,856]: attribute5 : 0.0450  
[2018-09-17 21:43:20,856]: attribute3 : 0.0444  
[2018-09-17 21:43:20,856]: attribute15 : 0.0429  
[2018-09-17 21:43:20,856]: attribute4 : 0.0421  
[2018-09-17 21:43:20,856]: attribute6 : 0.0319  
[2018-09-17 21:43:20,856]: attribute11 : 0.0297 
2. 参数`-s 2 -e 18 -l 3`   
   `-s 2`的意思是说从第二个特征开始，及attribute14  
   `-e 18`的意思是说从第18个特征结束，及attribute4  
   `-l 3`的意思是指每次选择添加3个特征，所以程序便会依次从[attribute14],[attribute14,attribute17,attribute19,attribute18],......,  
[attribute14,attribute7,attribute19,attribute18,attribute17,attribute9,attribute1,attribute10,attribute2,attribute16,attribute20,attribute8,attribute13,attribute5,attribute3,attribute15,attribute4]寻找最优的。
3. 其中终端的显示会自动保存到Logs目录里。    
   精确度和F值保存在了accuracy_f1.csv里。  
   降维后的数据集则保存在了deimensionReduction_dataset.csv里。  
### 注意： 
    MRMD2.0中用到的mrmr会随着样本集的维度增高，执行速度会变得很慢。所以程序对mrmr的特征选择做了一定的限制：具体如下：  
这里规定m =mrmr选择的特征数，n = 数据集的特征数。
        n < 500: n = L    
        n 属于区间(500,2000)时：m=100  
        n 属于区间(2000,5000)时：m=80  
        n 属于区间(5000,7000)时：m=60  
        n 属于区间(7000,10000)时：m=30  
        n > 10000 : n = 10  
如果想自己指定m的数量，如120，可以输入 -m 120。完整命令如下：  
`python mrmd2.0.py -i 20.csv -s 2 -e 18 -l 3 -e 120 -o accuracy_f1.csv -c deimensionReduction_dataset.csv` 

       


   
