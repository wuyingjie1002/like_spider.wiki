like spider framework instructions

## 1.Configuration file description
config.py: This file gets the file of the current project configuration when the framework is executed, no need to understand and change

config_example.py: This file is your current project configuration file. You need to copy this file to your development directory and change it to the configuration required by the current project. The file name is best to use config_ plus the project name, for example: config_spider1.py

### Mysql database configuration

DB_HOST: database host name

DB_USER: database account

DB_PASSWORD: database password

DB_PORT: database port

DB_NAME: database name

DB_CHARSET: database character set

### Http request configuration

TIME_OUT: request expiration time, unit: second

HEADERS: proxy User-Agent, this parameter is a list type, you can configure multiple, randomly select one when accessing.

PROXIES: proxy ip, this parameter is a list type, you can configure multiple, randomly select one when accessing.

PHANTOMJS: this parameter has expired.

FIREFOX_DRIVER: absolute path of firefoxdriver geckodriver, if you do not need to get the webpage after javascript is running, you can ignore this.

WAIT_TIME: webdriver waits for the page to finish loading, unit: second.

### File generation configuration

LOG_DIR: Program execution log, if enabled, to ensure write access to this directory.

EXCEL_DIR: this parameter has expired.

Note: In the actual development process, when you need to import like_spider, you need to import config_spider1 first, the name here is the name of the configuration file you copied and modified, pay attention to your directory hierarchy when importing.


## 2.Http request description(Simulated login is automatically implemented using the Session class of requests.)
request.py

First, instantiate the Request object

`from like_spider import Request`
`req = Request()`

### (1).get: get request

Parameter:

url: access url, string type, this parameter must pass

data: the data to be transferred, the dictionary type, for example: {'test': 'test'}, no data can not pass this parameter

referer: source url, string type, no data can not pass this parameter

returns: get the page content, access failure will return an empty string

`res = req.get('http://xxx.xxx.xxx')`

### (2).post: post request

Parameters and return content are the same as the get function

`res = req.post('http://xxx.xxx.xxx', data = {'test':'test'})`

### (3).final: webdriver loads and runs the javascript inside the page and returns the final web content.

The parameter is only url, ibid.

`res = req.final('http://xxx.xxx.xxx')`

### (4).downloadImg: download image

Parameter:

url: image url, string type, this parameter must pass

fileName: image name, string type, this parameter must pass

referer: source url, string type, no data can not pass this parameter

no return data

`req.downloadImg('http://xxx.xxx.xxx', '/home/test.jpg')`


## 3.Html extraction instructions
html.py

Instantiate Html objects

`from like_spider import Html`
`html = Html()`

### (1).setHtml: set the html string to be processed currently

Parameter:

html: the html string to be processed currently, the string type, this parameter must pass

### (2).setTag: set the content of the html tag you want to extract. You must call setHtml to set html before calling this function. This function can be called continuously according to the child relationship of the tag, and finally the label content of the last setting will be extracted. Finally, it must be Call the getData function to get the result

Parameter:

tagName: tag name, string type, for example: div, span..., this parameter must pass

setAttr: the tag attribute to be set, the dictionary type, for example: {'id': 'i1', 'class': 'c1'}, no need to specify the attribute can not pass this parameter

getAttr: the tag attribute to be extracted, the list type, for example: ['href', 'value'], no need to get the attribute, you can not pass this parameter

haveFoot: whether there is an end tag, the default is True, if you want to extract img, input such a tailless tag, this parameter needs to be set to False

### (3).getData: get the extracted html tag content and the required tag attributes

Returns: the tag content and the tag attributes that need to be obtained, the list type, for example: [{'attr':{'a1':'v1', 'a2':'v2'}, 'content':'t1'}], Each element in the list is a dictionary. The attr element in the dictionary corresponds to the tag attribute you want to get, and the content element corresponds to the tag content

Example:

`content = '''`
`<div class = "c1">`
	`<img src = "test">`
	`<p class = "p1">`
		`<img src = 'imgsrc1'>`
		`<a href = "href1">text1</a>`
	`</p>`
	`<a href = "test1">test1</a>`
	`<p class = "p1">`
		`<img src = 'imgsrc2'>`
		`<a href = "href2">text2</a>`
	`</p>`
	`<a href = "test2">test2</a>`
	`<p class = "p2">`
		`<img src = 'imgsrc3'>`
		`<a href = "href3">text3</a>`
	`</p>`
`</div>'''`

I want to get the src attribute of the img tag in the p tag of each class="p1". The code is as follows:

`imgMatch = html\`
	`.setHtml(content)\`
	`.setTag('p', setAttr = {'class':'p1'})\`
	`.setTag('img', getAttr = ['src'], haveFoot = False)\`
	`.getData()`
`print(imgMatch)`

Output result:

`[`
	`{'attr': {'src': 'imgsrc1'}, 'content': "<img src = 'imgsrc1'>"}, `
	`{'attr': {'src': 'imgsrc2'}, 'content': "<img src = 'imgsrc2'>"}`
`]`

If you want to get the above label, you also need to get the href attribute and text content of the a tag in the p tag of each class="p1". The code is as follows:

`pMatch = html\`
	`.setHtml(content)\`
	`.setTag('p', setAttr = {'class':'p1'})\`
	`.getData()`
`for p in pMatch:`
	`imgMatch = html\`
		`.setHtml(p['content'])\`
		`.setTag('img', getAttr = ['src'], haveFoot = False)\`
		`.getData()`
	`aMatch = html\`
		`.setHtml(p['content'])\`
		`.setTag('a', getAttr = ['href'])\`
		`.getData()`
	`print(imgMatch[0]['attr']['src'], aMatch[0]['attr']['href'], aMatch[0]['content'])`

Output result:

`imgsrc1 href1 text1`
`imgsrc2 href2 text2`


### 4.Mysql operation instructions
mysql.py

Instantiate a Mysql object

`from like_spider import Mysql`
`mysql = Mysql()`

### (1).insert: insert data

Parameter:

sql: sql statement, string type, this parameter must pass

data: parameters to be replaced in the sql statement, tuple type, this parameter must pass

Returns: the new primary key id value generated after mysql insert

`sql = "INSERT INTO test (f1, f2) VALUES (%s, %s)"`
`newId = mysql.insert(sql, (1, 2))`

### (2).update: update data

Same as above

`sql = "UPDATE test set f2 = %s WHERE f1 = %s"`
`mysql.update(sql, (1, 2))`

### (3).delete: delete data
Parameters and calling methods are the same as above

### (4).getRow: get a row of data
Parameters and calling methods are the same as above

### (4).getCol: get a column of data
Parameters and calling methods are the same as above

### (4).getOne: get a field value in a row of data
Parameters and calling methods are the same as above

### (4).getAll: get multiple rows of data
Parameters and calling methods are the same as above


## 5.Excel file storage instructions
excel.py

Instantiate an Excel object

`from like_spider import Excel`
`excel = Excel()`

### (1).loadFile: load excel file

Parameter:

fileName: excel file name, string type, this parameter must pass

Class attribute:

self.sheets: all sheet names of the excel file

`excel.loadFile('/home/test.xlsx')`

### (2).loadSheet: load a sheet of excel file

Parameter:

sheet: sheet name, string type, this parameter must pass

Class attribute:

self.rows: the total number of Excel file lines

self.cols: the total number of columns in the excel file

`excel.loadSheet('sheet1')`

### (3).getValue: get the unit value of a column of a row

Parameter:

row: number of rows, integer type, this parameter must pass

col: number of columns, integer type, this parameter must pass

Returns: the unit value of a column of a row

`value = excel.getValue(1, 2)`

### (4).saveFile: store data in excel file, and the data will eventually be saved to the first sheet of the file

Parameter:

data: the data to be saved, list type, this parameter must pass

fileName: excel file name, string type, this parameter must pass

`data = [[1,2,3],[4,5,6]]`
`excel.saveFile(data, '/home/test.xlsx')`

### (5).appendFile: append data to the excel file, the data will eventually be saved to the first sheet of the file

Parameter:

data: the data to append, list type, this parameter must pass

fileName: excel file name, string type, this parameter must pass

sheet: the sheet name of the original data, string type, if this parameter is not passed, the data of the first sheet will be obtained by default

`data = [[1,2,3],[4,5,6]]`
`excel.appendFile(data, '/home/test.xlsx')`

## 6.Firefox headless mode operation instructions (need to configure FIREFOX_DRIVER parameters, and install firefox browser)
fireFox.py

Instantiate an FireFox object

`from like_spider import FireFox`
`ff = FireFox()`

Parameter:

show: display browser window, bool type, this parameter can not be passed, the default is False

`ff = FireFox(True)`

### (1).load: open firefox to load a link

Parameter:

url: the url that needs to be loaded, string type, this parameter must pass

sleepTime: time to wait, integer type, this parameter can not be passed

Class attribute:

self.content: current content of the page

`ff.load('http://xxx.xxx.xxx')`

### (2).refresh: browser refresh page

Parameter:

sleepTime: time to wait, integer type, this parameter can not be passed

Class attribute:

self.content: current content of the page

`ff.refresh()`

### (3).click: mouse click on an element

Parameter:

elementXpath: the element that needs to be clicked (xpath syntax), string type, this parameter must pass

waitElementXpath: need to wait for the element to appear (xpath syntax), string type, this parameter can not be passed

sleepTime: time to wait, integer type, this parameter can not be passed

Class attribute:

self.content: current content of the page

`ff.click('//div[1]', sleepTime = 20)`

### (4).moveTo: mouse move to an element

Parameter:

elementXpath: the element to move to (xpath syntax), string type, this parameter must pass

waitElementXpath: need to wait for the element to appear (xpath syntax), string type, this parameter can not be passed

sleepTime: time to wait, integer type, this parameter can not be passed

Class attribute:

self.content: current content of the page

`ff.moveTo('//div[1]', sleepTime = 20)`

### (5).scrollTo: page scrolls to a location

Parameter:

xpos: X-axis coordinate, integer type, this parameter must pass

ypos: Y-axis coordinate, integer type, this parameter must pass

waitElementXpath: need to wait for the element to appear (xpath syntax), string type, this parameter can not be passed

sleepTime: time to wait, integer type, this parameter can not be passed

Class attribute:

self.content: current content of the page

`ff.scrollTo(0, 200, sleepTime = 20)`

### (6).scrollToBottom: page scrolls to the bottom

Parameter:

waitElementXpath: need to wait for the element to appear (xpath syntax), string type, this parameter can not be passed

sleepTime: time to wait, integer type, this parameter can not be passed

Class attribute:

self.content: current content of the page

`ff.scrollToBottom(sleepTime = 20)`

### (7).setValue: set the value attribute of an element, such as input

Parameter:

elementXpath: the element that need to be set (xpath syntax), string type, this parameter must pass

value: the value to be set, string or integer type, this parameter must pass

Class attribute:

self.content: current content of the page

`ff.setValue('//input[1]', '123')`

### (8).setText: set the html content of an element

Parameter:

elementXpath: the element that need to be set (xpath syntax), string type, this parameter must pass

value: the value to be set, string or integertype, this parameter must pass

Class attribute:

self.content: current content of the page

`ff.setText('//a[1]', '123')`

### (9).switchToFrame: switch to frame

Parameter:

elementXpath: the frame element (xpath syntax), string type, this parameter must pass

sleepTime: time to wait, integer type, this parameter can not be passed

Class attribute:

self.content: current content of the page

`ff.switchToFrame('//iframe[1]')`

### (10).returnToPage: switch from the frame to the main page

Parameter:

sleepTime: time to wait, integer type, this parameter can not be passed

Class attribute:

self.content: current content of the page

`ff.returnToPage()`

### (11).screenShot: take a screenshot and generate a picture

Parameter:

fileName: the image name, string or integertype, this parameter must pass

`ff.screenShot('/home/test.png')`

### (12).quit: exit firefox, get this function after getting the data needed, save memory, should be used corresponding to load function

`ff.quit()`

Note: In actual development, when instantiating each object, you can

`from like_spider import *`

Then instantiate the object as needed


## 7.General function description

### (1).filterBlankChar: Clear all whitespace characters in the string
Parameter:

sourceStr: source string

### (2).escapeString: Escape all special characters in the string
Parameter:

sourceStr: source string

### (3).executeLog: Generate program execution log, automatically create month directory, log file named by date
Parameter:

content: information to log to the log file

### (4).zipCompress: Package single or multiple files into a zip archive
Parameter:

fileList: file path list

outputPath: generated compressed package path