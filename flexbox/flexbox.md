# FLEXBOX 

## DIRECTION
* row
* column

````text
<View style={{
    width: '100%', 
    height: '100%', 
    flexDirection: 'row'
    }}>
````
## JUSTIFY CONTENT
* flex-start
* center
* flex-end
* space-between
* space-around

````text
<View style={{
    width: '100%', 
    height: '100%', 
    flexDirection: 'column', 
    justifyContent: 'space-between'
    }}>
````
## ALIGN ITEMS
* stretch
* flex-start
* flex-end
* center
* baseline 
````text
<View style={{ 
    width: '100%', 
    height: '100%', 
    flexDirection: 'column', 
    justifyContent: 'center',
    alignItems: 'stretch'
    }}>
````

## FLEX WRAP

* nowrap
* wrap
* wrap-reverse

````text
<View style={{ 
    width: '100%', 
    height: '100%', 
    flexDirection: 'column', 
    justifyContent: 'center',
    alignItems: 'center',
    flexWrap: 'wrap'
    }}>

````

## FLEX GROW
* Item level
````text
<View style={{
    flexGrow: 1, 
    backgroundColor: 'powderblue'
    }}>
    <Text>Linha 11</Text>
</View>
````

## FLEX SHRINK
* Item level
````text
<View style={{
    flexShrink: 1, 
    flexBasis: 300, 
    backgroundColor: 'powderblue'
    }} >
    <Text>Linha 11</Text>
</View>
````