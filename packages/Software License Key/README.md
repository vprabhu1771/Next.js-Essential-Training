```
https://www.npmjs.com/package/software-license-key
```

```
npm install software-license-key
```

```
const SoftwareLicenseKey = require('software-license-key');

// Initialize (automatically generates an RSA key pair if none are passed)
const slk = new SoftwareLicenseKey();

// Generate a license with embedded customer/tier data
const license = slk.generateLicense({
  user: 'jane@example.com',
  plan: 'pro',
  expires: '2027-01-01'
});

// Validate the key using the public key
const decodedData = slk.validateLicense(license);
console.log(decodedData);
```
