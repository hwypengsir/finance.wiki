新浪封锁

    import scrapy
    import os
    import re

    def getUrlset():
        urlSet = []
        dir_Sh = "D:\qianlong\qijian\QLDATA\history\SHASE\weight"
        files = os.listdir(dir_Sh)
        for file in files:
            url = "http://vip.stock.finance.sina.com.cn/corp/go.php/vCI_CorpInfo/stockid/" + file[:-4] +".phtml"
            urlSet.append(url)
        dir_Sz = "D:\qianlong\qijian\QLDATA\history\SHASE\weight"
        files = os.listdir(dir_Sz)
        for file in files:
            url = "http://vip.stock.finance.sina.com.cn/corp/go.php/vCI_CorpInfo/stockid/" + file[:-4] +".phtml"
            urlSet.append(url)
        return  urlSet


    class QuotesSpider(scrapy.Spider):
        name = "stockInfo"
        start_urls = getUrlset()

        def parse(self, response):
            company = re.findall("[0-9]{6}",response.url)[0]
            filename = '%s_info.html' % company
            with open(filename, 'wb') as f:
                f.write(response.body)
