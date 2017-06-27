# Building j2slib (The Runtime Library)

_(Requires environment as described in [Building Java2Script itself](BuildingJ2S))_ 

- In Eclipse 
  - open project 'net.sf.j2s.lib' in the Project or Package Explorer.
  - Right-click "build/build.xml" and select "Run As > Ant Build"
  - _(The build will start, with output written to the Eclipse console)_
  - Check the output. If it contains errors like `java.io.FileNotFoundException: ... j2slib.z.js`
    - repeat: Right-click "build/build.xml" and select "Run As > Ant Build"
    - (See [issue #15](https://github.com/java2script/java2script/issues/15) for details)
  - In the project directory of 'net.sf.j2s.lib' you will find a directory `j2slib` with the freshly build runtime library.

 