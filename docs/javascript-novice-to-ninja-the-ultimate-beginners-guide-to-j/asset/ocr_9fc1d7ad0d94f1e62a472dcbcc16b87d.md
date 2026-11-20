```
filename: 'bundle.js',
path: __dirname
}
});
```

This can be run using the following line of code in the terminal:

```
./node_modules/.bin/webpack
```

We can use npm to simplify this. Update the "scripts" property in your package.json file to the following:

```
"scripts": {
  "test": "echo \\"Error: no test specified\\" && exit
  → 1",
  "build": "webpack"
}
```

Now you can run Webpack using the following command:

```
npm run build
```

![](bbox=[0.11, 0.66, 0.16, 0.71])

# Running Other Processes, Too

The technique above can be used to run other processes, by adding them as properties of the scripts object. npm's run command can then be used to run the code specified.

The property name build is arbitrary (although it is the convention), and it could be named anything ... even webpack.