A HTTP POST request to any of the api call-urls returns a [JSON](http://jsonapi.org/) response. 
The JSON response is of the following format:
```
{
message:<status or error message here>,
raw:<information of the fields here; in the raw format (without any post processing)>,
filtered:<information of the fields here; with post processing>
}
```

* **message** : is a JSON-field whose value is a string containing the information about the execution of the request. It has the value "success" if the request is neatly executed. Otherwise, the info regarding the Warning or Error raised is shown in this field.
* **raw** : This JSON-key corresponds to the data which is extracted from the uploaded card without any post processing. All text data in this field is in the unicode format. The data extracted is in the form given in the below section.
* **filtered** : As the name suggests, this key corresponds to the extracted data after the post processing. The post processing includes encoding the extracted text in ascii (from unicode), ignoring any out of range characters and matching the identity-fields (like name, DOB, PAN number, UID etc) using [regular expression](https://en.wikipedia.org/wiki/Regular_expression).
Using this JSON-field as the source of extracted data is recommended in most situations. However, checks must be done on the identity-fields locally to validate the correctness of the data (e.g A PAN number should be of 10 alpha-numeric characters only and can be verified via online pan verification sources). The information extracted may not be always absolutely correct depending upon the quality of the image uploaded. Hence, in the cases where local validation of the data fails, 'raw' JSON-field should be used as the source of data and corresponding identity-fields should be extracted from the raw text manually.