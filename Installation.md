# Installing

There are a number of ways to install **gia.ui**. If you're just getting started, we recommend downloading compressed package.

It's also possible to manually install **gia.ui** into your project through `git` repo, `npm`, `bower`.

## Manual Setup

### Basic Template

To manually set up the basic template, first download it with `git`:
```sh
$ git clone https://github.com/coadotvn/gia.ui project_name
```
Then open the folder in your command line, and install the needed dependencies:
```sh
$ cd project_name
$ bower install
```

## CSS Download
If you aren't into `Stylus`, we have a starter template with compiled `CSS` and `JavaScript`, as well as a starting `index.html` file for you to hack on. Just unzip and get coding!

<a href="#" class="bt a">Download CSS Version</a>

### HTML Starter Template
````html
<!doctype html>
<html class="no-js" lang="en">
	<head>
		<meta charset="utf-8" />
		<meta http-equiv="x-ua-compatible" content="ie=edge">
		<meta name="viewport" content="width=device-width, initial-scale=1.0" />
		<title>Foundation Starter Template</title>
		<link rel="stylesheet" href="css/foundation.css" />
	</head>
	<body>
		<h1>Hello, world!</h1>

		<script src="js/vendor/jquery.min.js"></script>
		<script src="js/vendor/what-input.min.js"></script>
		<script src="js/foundation.min.js"></script>
		<script>
			$(document).foundation();
		</script>

	</body>
</html>
````

## CDN Links
The folks at [cdnjs.com](https://cdnjs.com) host the compressed **gia.ui** `CSS` and `JavaScript` for us. Just drop one of these `<script>` tags into your `HTML` and you're set:
````html
<!-- Compressed CSS -->
<link rel="stylesheet" href="//cdnjs.com/gia.ui/0.0.1/gia.ui.min.css">
<!-- Compressed JavaScript -->
<script src="//cdnjs.com/gia.ui/0.0.1/gia.ui.min.js"></script>
````

## Package Managers
**gia.ui** is available on `npm`, `bower`. The package includes all of the source `Stylus` and `CoffeeScript` files, as well as compiled `CSS` and `JavaScript`, in uncompressed and compressed flavors.

- `npm`:
```sh
npm install gia.ui
```
- `bower`:
```sh
bower install gia.ui
```

### Package Contents
Here's what comes in the package.
- **dist/**: Compiled `CSS` and `JavaScript` files.
- **docs/**: Documentation files.
- **src/**: Source `Stylus` and `CoffeeScript` files.
    - **components/**: `Stylus` components.
    - **gia.ui.styl**: Main `Stylus` file.
    - **keywords.styl**: Class name, String variable mapping file.
    - **settings.styl**: Main Settings file.

## Other Integrations
The **gia.ui** community has helped us integrate the framework into `Rails`, `WordPress`, `Django`, and more. Head to my resources page to find even more ways to use **gia.ui**.