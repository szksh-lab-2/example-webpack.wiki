```javascript
import glob from 'glob';
import ExtractTextPlugin from 'extract-text-webpack-plugin';
const extractSCSS = new ExtractTextPlugin('style.css');
glob.sync('./app/assets/scss/**/*.scss');
```