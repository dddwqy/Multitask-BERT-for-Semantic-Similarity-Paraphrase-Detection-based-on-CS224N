# Multitask-BERT-for-Semantic-Similarity-Paraphrase-Detection-based-on-CS224N
本项目基于bert模型进行编写，实现了一个多任务预测模型：\
1.句子情感分析\
2.句子对是否可以互为复述检测\
3.句子对语义相似度预测

# 相比于baseline，本项目实现了
1.Multitask shared encoder：相比于原始的bert模型，该模型可以同时用于预测上述三种任务\

# 本项目使用的数据集
1.句子情感分析：SST数据集\
2.句子对复述检测: para数据集\
3.句子对语义相似度预测: STS数据集\

SST Acc: \
para Acc: \
STS Pearson p: \
