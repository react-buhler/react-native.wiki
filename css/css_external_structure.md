# CSS EXTERNAL STRUCTURE
````text
import {colors, fonts, metrics} from './index';
 
const general = {
    container: {
        flex: 1,
        backgroundColor: colors.background,
    },
    section: {
        margin: metrics.doubleBaseMargin,
    },
    sectionTitle: {
        color: colors.text,
        fontWeight: 'bold',
        fontSize: fonts.regular,
        alignSelf: 'center',
        marginBottom: metrics.doubleBaseMargin,
    },
    text3:{
        fontSize:fonts.input,
        color:'blue',
        fontWeight:'bold',
        borderWidth:2,
        borderColor:'black',
        padding:10,
    },
};
   
export default general;
````

````text
const colors = {
    header: '#333333',
    primario: '#069',
    };

export default colors;
````

````text
const fonts = {
    input: 16,
    regular: 14,
    medium: 12,
    small: 11,
    tiny: 10,
 };
 export default fonts;
````

````text
import { Dimensions, Platform } from 'react-native';

const { width, height } = Dimensions.get('window'); // Desestruturamento (ES6) 
const metrics = {
    smallMargin: 5,
    baseMargin: 10,
    doubleBaseMargin: 20,
    screenWidth: width < height ? width : height,
    screenHeight: width < height ? height : width,
    tabBarHeight: 54,
    navBarHeight: (Platform.OS === 'ios') ? 64 : 54,
    statusBarHeight: (Platform.OS === 'ios') ? 20 : 0,
    baseRadius: 3,
};
 
 export default metrics;
````