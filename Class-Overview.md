This section presents a brief overview of the classes. How to use the classes is specified in the links.

<dl>
<dt><code>DataIn</code>/<code>DataOut</code></dt><dd>These objects are high level objects that the majority of the code will be using. They are used to write all the data to</dd>
<dt><code>DataSerializable</code>/<code>DataConverter</code></dt><dd>All classes that want to be serialized must either implement <code>DataSerializable</code> or have a <code>DataConverter</code> registered (See [[Making Serializable Classes]])</dd>
<dt><code>DataOutRoot</code></dt><dd>This object is the top level DataOut object. It is the exact same as a <code>DataOut</code>, but can also be converted to <code>PData</code></dd>
<dt><code>PData</code></dt><dd>Short for "primitive data", it is an intermediate step between the raw text output and the high level <code>DataIn</code>/<code>DataOut</code> classes. The conversion to/from this class resolves the complexities of circular references and multiple references to the same instance. By converting through this stage, it is easy to have multiple output formats.</dd>
<dt><code>DataLoader</code></dt><dd>This interface specifies the methods for something that can read/write PData to/from a file. The only provided implementation so far is <code>JSONLoader</code>. (See [[Saving and Restoring Data]])</dd>
</dl>