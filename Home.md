
# You can manage image input from already uploaded images in your form why that library.

### How to Use<br>

Insert these scripts & stylesheets in your body<br>

`<link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.4/css/bootstrap.min.css" />`<br>
`<link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.4/css/bootstrap-theme.css" />`<br>
`<link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/font-awesome/4.3.0/css/font-awesome.min.css" />`<br>
`<link rel="stylesheet" href="css/imagemanager.css" />`<br>
`<link rel="stylesheet" href="css/image-picker.css" />`<br>

`<script src="//cdnjs.cloudflare.com/ajax/libs/jquery/2.1.4/jquery.min.js"></script>`<br>
`<script src="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.4/js/bootstrap.min.js"></script>`<br>
`<script src="js/imagemanager.js"></script>`<br>


put that code in HTML<br>

`<div class="row">`<br>
`<div class="col-md-12">`<br><br>

 `<div class="form-group">`<br>
    `<div class="imagemanager"></div>`<br>
 `</div>`<br>
`</div>`<br>
`</div>`<br>

and this in your Script<br>

`<script>`<br>
`$('.imagemanager').imagemanager({`<br>
		`ajaxLink:'./images.html',`<br>
		`multiSelect:true,`<br>
		`inputTagName: "imager[]"<br>	`
		
	`});`<br>

`</script>`<br>


> _that's it enjoy!!!_

### options are: <br>
**ajaxLink**: link of loaded file in modal for selection of images (string)<br>
**addButtonText**: Text over add image button (string)<br>
**addButtonClass**: bootstrap classes over button or your custom class to
put css over button (string)<br>
**multiSelect**:  for multiple selection (bool)<br>
**ittrateItem**: to load already added item in form (JSON object),<br>
**inputTagName**: Input tag name to parse value in form, put [] after name
for multiselect (string)