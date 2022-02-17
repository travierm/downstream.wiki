## Nginx
**Error Message:** 403 Forbidden after init install

**Solution:** Remove default config from Nginx /site-enabled/

## NPM install error
**Error Message:**
Error: pngquant failed to build, make sure that libpng-dev is installed

**Solution:**
sudo apt-get install build-essential libpng-dev

## Reloading .env.testing
```bash
php artisan config:cache --env=testing
```