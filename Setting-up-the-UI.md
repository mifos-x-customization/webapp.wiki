To access the UI you need to deploy it locally.

1. Setup apache2 server

`apt install apache2`

2. Then clone `https://github.com/mifos-x-customization/webapp`

3. Install npm

`curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -`

`apt install nodejs`

4. Run the npm commands under eh UI directory or the source code.

`npm install `

`npm install -g bower`
`npm install -g grunt-cli`

5. Build the source code

`grunt prod`

6. There will be a folder by dist/webapp

You need to copy the build folder under apache2 html directory which is in `/var/www/ `

6. Now you can simply access it using the API .

Thanks 