    import os
    import re

    def getUrls():
        with open(r'd:\tutorial\tutorial\spiders\urls.txt', 'w') as f:
            dir_Sh = "D:\qianlong\qijian\QLDATA\history\SHASE\weight"
            files = os.listdir(dir_Sh)
            for file in files:
                url = "http://vip.stock.finance.sina.com.cn/corp/go.php/vCI_CorpInfo/stockid/" + file[:-4] +".phtml"
                f.write(url+"\n\r")
            dir_Sz = "D:\qianlong\qijian\QLDATA\history\SZNSE\weight"
            files = os.listdir(dir_Sz)
            for file in files:
                url = "http://vip.stock.finance.sina.com.cn/corp/go.php/vCI_CorpInfo/stockid/" + file[:-4] +".phtml"
                f.write(url+"\n\r")