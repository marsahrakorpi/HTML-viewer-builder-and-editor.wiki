# Packages

### Engine
The engine package deals with the logic and functionality of the program, such as building the UI, reading and writing files, and handling the programming logic. 

### Dialogs
The dialogs package has a few classes that handle "external operations", such as building the UI for editing and creating HTML elements, and handling the CSS edits. Any changes to files are handled by the engine package, and the dialogs are only repsonsible for showing the dialog UI and passing information to the engine.

### Listeners
The listeners package has most of the listeners used in this project. Some listeners are written directly into the engine instead where appropriate. 

***

# Cool things

### MongoDB

**The MongoDB user has READ ONLY privileges. Making changes to the db with this user is not possible.**

The initial entries to the MongoDB were created by running a script using the [jsoup: Java HTML Parser](https://jsoup.org/) library's [Jsoup.connect(String url) method](https://jsoup.org/apidocs/org/jsoup/Jsoup.html#connect-java.lang.String-) that ran through the [W3Schools HTML Reference](https://www.w3schools.com/tags/ref_byfunc.asp) and inserted documents into the database. This created a \<tag>New Element<\/tag> entry in the database, which would then have to be manually altered to include the element specific attributes.

Sadly, the script has been lost somewhere. It was just a one-time runnable thing anyway. For more information on the MongoDB implementation, see the [Wiki page about MongoDB](https://github.com/Gizwiz/HTML-viewer-builder-and-editor/wiki/MongoDB) 

**Connecting to the MongoDB**
```java
MongoClient mongoClient = new MongoClient(new MongoClientURI("mongodb://user:password@ds151024.mlab.com:51024/htmlelements"));
MongoDatabase db = mongoClient.getDatabase("htmlelements");
MongoCollection<Document> elementsCollection = db.getCollection("elements");
```

**Parsing JSON from MongoDB in extreme shortform, super abridged**
```java

JSONArray attrObj;
JSONObject object = new JSONObject(doc.toJson());

attrObj = object.getJSONArray("attributes");
    for (int i = 0; i < attrObj.length(); i++) {
	JSONObject objectFromArray = attrObj.getJSONObject(i);
			Iterator<String> iterator = objectFromArray.keys();
			while (iterator.hasNext()) {
                            JSONArray keyArray = objectFromArray.getJSONArray(key);
                            for (int j = 0; j < keyArray.length(); j++) {
                                 JSONObject lastObject = keyArray.getJSONObject(j);
                                 String type = lastObject.names().get(0).toString();
                                 //Depeding on the type of the attribute, it will start building the UI.
                                 //Having set values or being able to input px, em, % etc will have different results
                            }
                        }  
    }
```

### JavaFX

[About JavaFX WebView](https://docs.oracle.com/javafx/2/webview/jfxpub-webview.htm).<br>
JavaFX WebView basically adds a web browser into a Java application. It is very much possible to normally browse the web with the current JavaFX WebView implementation in this program, however it has been made difficult because the address bar was not implemented. Adding an \<a> tag and directing it to a website will work fine, however \<a> tags do not function in the program yet :( . 

```java
	public static WebView webView;
	public static WebEngine webEngine;
	private final JFXPanel fxPanel = new JFXPanel();

	Platform.runLater(new Runnable() { // this will run initFX as JavaFX-Thread
		@Override
		public void run() {
			initFX(fxPanel, pageURL);
		}
	});

	private static void initFX(final JFXPanel fxPanel, String url) {
		Group group = new Group();
		Scene scene = new Scene(group);
		fxPanel.setScene(scene);
		Main.webView = new WebView();
		webView.isResizable();
		group.getChildren().add(webView);
		webView.setPrefSize(tabbedPane.getSize().width - 10, tabbedPane.getSize().height - 20);

		// Obtain the webEngine to navigate
		loadingPanel.loadingMessage.setText("Initializing JavaFX...");
		Main.webEngine = webView.getEngine();
		if (url == null) {
			url = "https://www.google.com";
		}
		try {
			File f = new File(url);
			webEngine.load(f.toURI().toString());
		} catch (NullPointerException e) {
			// TODO Auto-generated catch block
			System.out.println("Catch");
			webEngine.load("https://www.google.com");
			e.printStackTrace();
		}
		loadingPanel.addProgress();
	}

	public static void updateFX(String url) {
		File f;
		if (url == null || url.equals("") || url.equals(null)) {
			Main.webEngine.load("htt://www.google.com");
		} else {
			f = new File(url);
			try {
				Main.webEngine.load(f.toURI().toString());
			} catch (NullPointerException e) {
				// TODO Auto-generated catch block
				return;
			}
		}

	}

```

### Apache Commons FileUtils

[Apache CommonsIO](https://commons.apache.org/proper/commons-io/) Library <br>
[Apache  CommonsIO FileUtils Documentation](https://commons.apache.org/proper/commons-io/javadocs/api-2.5/org/apache/commons/io/FileUtils.html)

Copying user's work files to temp dir and handling them there. This will make it so that changes are not automatically saved over the user's existing files. Saves are prompted and agreed upon by the user.

Temp directories and files are (or at least should be) deleted when the program exits.

```java
		// copy to temp
		File sDir = new File(Main.rootFolder);
		try {
			Path tempDir = Files.createTempDirectory("HTMLEdit");
			Main.tempDir = tempDir.toString();
			FileUtils.copyDirectory(sDir, tempDir.toFile());
		} catch (IOException e1) {
			e1.printStackTrace();
		}

		// set temp dir to delete on exit
		Path rootPath = Paths.get(Main.tempDir);
		try {
			Files.walk(rootPath, FileVisitOption.FOLLOW_LINKS).sorted(Comparator.reverseOrder()).map(Path::toFile)
					.forEach(File::deleteOnExit);
		} catch (IOException e1) {
			e1.printStackTrace();
		}
```

### Java Color Chooser and CSS property writing

CSS property parsing and writing done with [ph-css: Java CSS 2 and CSS 3 parser and builder](https://github.com/phax/ph-css)

```java
		textColorButton.addActionListener(new ActionListener() {
			@Override
			public void actionPerformed(ActionEvent e) {

				Color c = JColorChooser.showDialog(Main.frame, "Choose a Color", Color.BLACK);
				if (c != null) {
					colorValue.setText(String.format("#%06x", c.getRGB() & 0x00FFFFFF));
					if (colorCheck.isSelected()) {
						writeCssProperty(getCssSelector(), "color", colorValue.getText());
					}
				}
			}
		});

	private void writeCssProperty(String selector, String property, String newValue) {
		Property prop = getProperty(selector, property);
		if (prop != null) {
			try {
				CSSValueImpl val = new CSSValueImpl();
				val.setCssText(newValue);
				prop.setValue(val);
			} catch (Exception e1) {
				// catch syntax errors, do nothing, doesn't matter
			}

			CSSFormat format = new CSSFormat();
			format.setRgbAsHex(true);
			File output = new File(Main.tempDir + "\\" + "HTMLTempCSS.css");
			try {
				// FileUtils.writeStringToFile(file, data, encoding);
				FileUtils.writeStringToFile(output, (String) stylesheet.getCssText(format), "UTF-8");
				Platform.runLater(new Runnable() {
					@Override
					public void run() {
						updateFX(tempHTMLFile.getAbsolutePath());
					}
				});
			} catch (IOException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}
		} else {
			CSSStyleRuleImpl r = getRule(elementNoTags);
			r.setCssText(elementNoTags + "{" + r.getStyle() + ";" + property + ":" + newValue + "}");
			CSSFormat format = new CSSFormat();
			format.setRgbAsHex(true);
			File output = new File(Main.tempDir + "\\" + "HTMLTempCSS.css");
			try {
				// FileUtils.writeStringToFile(file, data, encoding);
				FileUtils.writeStringToFile(output, (String) stylesheet.getCssText(format), "UTF-8");
				Platform.runLater(new Runnable() {
					@Override
					public void run() {
						updateFX(tempHTMLFile.getAbsolutePath());
					}
				});
			} catch (IOException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}
		}
	}

```