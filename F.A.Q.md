## NPM

### `npm install` Timeout and Failed

This is caused by npm memory leaks. You need larger than 2GB RAM on your machine. Or you can install node packages on another machine, and then copy `node_packages` folder to your server.

## Gulp

### CSS and JavaScript Are Not Compressed

Use:
```
gulp --production
```

## File Upload

### Cannot Upload Large Images

This is usually caused by PHP configuration. By default, PHP only allows uploading file smaller than 2MB. To extend this limitation, see <https://www.sitepoint.com/upload-large-files-in-php/>