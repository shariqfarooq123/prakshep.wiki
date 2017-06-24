

A HTTP POST request to any of the api call-urls returns a [JSON](http://jsonapi.org/) response. 
The JSON response to the aadhaar and pan APIs are different and are described in following sections:

# Aadhaar Response
The format of response to Aadhaar API is similar to following:
```
{
  "parentage": "S/O Father's name here", 
  "city": "Srinagar", 
  "uid": "xxxxxxxxxxxx", 
  "pin": "190015", 
  "dob": "xxxx-xx-xx", 
  "gender": "M", 
  "h.no.": "H no 94 C", 
  "yob": "xxxx", 
  "state": "Jammu and Kashmir", 
  "district": "Srinagar", 
  "location": "Budshah Nagar Natipora", 
  "message": "success", 
  "name": "Aadhaar holder's name"
}
```
# PAN response
The response PAN API is similar to following:

```
{
'message':<status or error message here>,
'raw':<information of the fields here; in the raw format (without any post processing)>,
'filtered':<information of the fields here; with post processing>
}
```

* **message** : is a JSON-field whose value is a string containing the information about the execution of the request. It has the value "success" if the request is neatly executed. Otherwise, the info regarding the Warning or Error raised is shown in this field.
* **raw** : This JSON-key corresponds to the data which is extracted from the uploaded card without any post processing. All text data in this field is in the unicode format. The data extracted is in the form given in the below section.

**Warning! Do not confuse json field 'raw' with the mode 'raw'. Mode 'raw' is specified in the url by the request and implies automatic card extraction is to be used. On the contrary, json field 'raw' is present in the response and characterizes the extracted data in raw format without any post processing.**

* **filtered** : As the name suggests, this key corresponds to the extracted data after the post processing. The post processing includes encoding the extracted text in ascii (from unicode), ignoring any out of range characters and matching the identity-fields (like name, DOB, PAN number, UID etc) using [regular expression](https://en.wikipedia.org/wiki/Regular_expression).
Using this JSON-field as the source of extracted data is recommended in most situations. However, checks must be done on the identity-fields locally to validate the correctness of the data (e.g A PAN number should be of 10 alpha-numeric characters only and can be verified via online pan verification sources). The information extracted may not be always absolutely correct depending upon the quality of the image uploaded. Hence, in the cases where local validation of the data fails, 'raw' JSON-field should be used as the source of data and corresponding identity-fields should be extracted from the raw text manually.

 

# Extracted data format
The extracted data present in the JSON response against 'raw' and 'filtered' keys is another JSON object of the following form:

```
{
'name': <extracted name of pan holder>,
'parent': <extracted parent's name of pan holder>,
'dob' : <extracted dob of pan holder>,
'pan' : <extracted pan number of pan holder>
}
```

# Example response
Suppose we POSTed an image of pan card (in any mode), we will get the response similar in structure to following:
```
{
'message':'success',
'raw':{
        'name':'Mr XYZ',
        'parent':'Mr Foo @'
        'dob':'1  01/11/1995',
        'pan':'ABCDEFGH89 \u2018'
       }
'filtered':{
        'name':'Mr XYZ',
        'parent':'Mr Foo'
        'dob':'01/11/1995',
        'pan':'ABCDEFGH89'
       }
}
```
Note: In the above response, JSON-field 'raw' has unfiltered information and contains unexpected characters like '@' here in 'parent' field. Note how this is corrected in 'filtered' JSON-field.