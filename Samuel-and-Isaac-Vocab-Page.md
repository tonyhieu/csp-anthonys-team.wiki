1. **Binary/Hexadecimal** - Binary is a base 2 system used by computers to represent data with 1's and 0's. Hexadecimal is a base 16 system that serves a similar purpose. It is often used for representing colors in hex format.
```$bg-color-light: #fff9d4;
$header-color-light: #fff9d4;
$nav-text-color-light: #0e1f33;
$content-text-color-light: #0e1f33;
$top-gradient-color-light: #fff9d4;
$bottom-gradient-color-light: #fbf4b5;
```
![Binary](http://www.sciencefriday.com/wp-content/uploads/2015/08/UTF8-Table-7802.png)

2. **Bit** - Bits are binary digits, the smallest unit of data in computing. A bit can either be a 1 or a 0, representing on or off.
* ```at_school = True``` The digit is either True (1) or False (0)
3. **Byte** - Bytes are strings of 8 bits each. These are the smallest usable units for computer storage.
![](https://www.researchgate.net/profile/Ozlem-Akinci-Sozer/publication/309168674/figure/fig2/AS:613447184162844@1523268614702/An-example-of-the-kind-of-byte.png)

4. **Lossless/Lossy Compression** - Both lossless and lossy compress files, causing lost data. But, lossless compresses less compared to lossy. Lossless is often used for text and images, while lossy is also used for images, but also with videos.

![](https://vivadifferences.com/wp-content/uploads/2021/05/images-1.png)


5. **HTTP** - HTTP stands for "HyperText Transfer Protocol", which is a protocol connecting web browsers and servers, sending things such as HTML pages to the user. 
![](https://miro.medium.com/max/689/1*4SEvcz6KvyaqOqBpJABTBg.png)

6. **GET** - GET requests have all the data needed in the URL.
```@app.route("/about")
def about():
    anthony_response = requests.request("GET", domain + "/api/anthony")
    isaac_response = requests.request("GET", domain + "/api/isaac")
    ethan_response = requests.request("GET", domain + "/api/ethan")
    erik_response = requests.request("GET", domain + "/api/erik")
    samuel_response = requests.request("GET", domain + "/api/samuel")
    return render_template("about.html", anthony=anthony_response.json(), isaac=isaac_response.json(), ethan=ethan_response.json(), erik=erik_response.json(), samuel=samuel_response.json())
```

7. **POST** - POST requests give extra data from the browser to the server in the message body. The difference between GET and POST requests are how data is sent to the server.
```@app.route("/login", methods=['POST', 'GET'])
def login():
    if request.method == 'POST':
            username = request.form['username']
            password = request.form['password']
            dbHandler.insertUser(username, password)
            users = dbHandler.retrieveUsers()
            return render_template('index.html', users=users)
    else:
        return render_template('login.html')
```

8. **CRUD** - CRUD stands for create, read, update, delete. CRUD is used for things that store information, such as databases.
![](https://s33046.pcdn.co/wp-content/uploads/2018/12/word-image-228.png)

9. **API/Library** - API stands for "application programming interface", which allows communication between applications. Libraries are collections of many 10. things that can be used in coding, such as files, scripts, functions, etc. APIs can be used to pull data from things like libraries. 
11. **Method** - Methods are similar to functions, but can only be called by an object. Methods allow objects to do specific functions.
12. **Object** - Objects are things that represent something and are referenced, which contain certain values. These can be variables, variables, or data structures.
13. **Procedures/Functions** - Procedures are parts of code that do a certain function. They are essentially instructions for the computer to do whatever the program was meant to do. Functions are similar to procedures but are used to return outputs from certain inputs.
14. **Data/procedural Abstraction** - Abstraction is separating what is shown and the actual data/details. This entails heavily simplifying what is shown compared to what is really going on behind the scenes. For example, this would be like running a program and using it without understanding or needing to understand the code being used.
15. **Blueprints** - Blueprints can be a plan of the software that is being made. It can also be a template for creating applications.