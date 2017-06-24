# API Host
The API is hosted at following IP: 

Host IP: 54.169.130.204 

Lets call this IP as 'host_ip' from now on.

# Calling API
Every API call must be a **HTTP POST** request and  **enctype="multipart/form-data"** to allow uploading of image via a multipart request. Multipart requests help in avoiding overwhelming the server as well as the source and are bandwidth friendly. Following link may be a useful resource for making a multipart request in Android:
<https://www.androidlearning.in/multipart-request-using-android-volley/>. 

An HTTP request with method type GET will return the HTML response (instead of JSON) rendering the browsable interface of the API. Browsable interface is for easy testing purposes only!
The form of the response to the HTTP POST request is given in the next page of documentation.

# Nomenclature of API calls
This API supports different modes having different parameters. These parameters are specified in the URL itself via clean url naming.

# Aadhaar API URL
The aadhaar API is simplistic and in development. Results are very accurate for high resolution images but can often fail to extract any information at all for lower resolutions and blurry images. It tries to detect the barcode on the card and extract info by decoding it. Hence it is recommended to have a higly focused and sharp image with clear bar code. This API has no hyper-parameters and thus has only one call-URL: 

`http:// host_ip / aadhaar`

As stated above, the image containing the aadhaar card has to be POSTed to the above URL via a multipart request. Although the uploaded image can have aadhaar card at any position and orientation, but having minimal background and horizontal orientation of card is highly preferred.

# Naming of PAN API URLs
Every PAN API call url is of the following form: 

` http:// host_ip / pan / mode / optional_bounds` 


where the parameters 'mode' and 'optional_bounds' are explained below.

## mode
mode can take one of three values:
* 'fit', 
* 'bounded' or 
* 'raw'. 



#### 'fit':
mode fit depicts that the card in the POSTed image is fit to whole image i.e. card covers the whole image, nothing else is present in the image and hence background is minimal.

#### 'bounded': 
mode bounded depicts that the image POSTed doesn't necessarily contain the fitted card. Rather, other objects or background may be present in the scene along with the card. However, In this case, bounds of the card in the image have to be provided to characterise the position and orientation of the card via 'optional_bounds' parameter as defined below.

#### 'raw': 
mode raw characterises that the image POSTed contains some background along with the card (as in 'bounded' mode) but no extra data about the position of card is known. This mode uses automatic card extraction algorithms to find out the card of given card_type in the image. However, this mode is still under development and may not give accurate results. The consumption of this mode as api is not recommended yet!


## optional_bounds
This parameter is not required in 'fit' and 'raw' modes but is **mandatory** when using 'bounded' mode. 
The bounds refer to the coordinates of the four corners of the card taking the top-left of the image as the origin and rightward and downward directions as positive directions of x and y respectively. This coordinate system is common in mobile and Computer Vision applications. 

The bounds are represented as a json-array of json-arrays in string form. And the coordinates are specified **starting from the top-left corner of the card and proceeding in clockwise direction**. If the subscripts t,b,l and r represent top, bottom, left and right respectively then the value of optional_bounds can be written in the following form:

` "[[x_tl, y_tl],[x_tr, y_tr],[x_br, y_br], [x_bl, y_bl]]" `

# Some examples of API call urls
* There is only one api call-url for aadhaar:

`http://host_ip/aadhaar`

to which image of aadhaar card has to be POSTed via a multipart request.

* Suppose we have a fitted image of a pan card from which we have to extract the information. 
To accomplish this, we will make a HTTP multipart request of method type POST to the following url: 

`http://host_ip/pan/fit`

* If we have an image of a pan card in which substantial background is present, we will have to specify the coordinates of the four corners of the card. Let these be (xi,yi), i = 1,2,3,4 for the four corners with i=1 representing the top-left corner and proceeding in the clock-wise direction. The url to which image have to be POSTed will be given as: 

`http://host_ip/pan/bounded/[[x1,y1],[x2,y2],[x3,y3],[x4,y4]]`