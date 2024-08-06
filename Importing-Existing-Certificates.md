You can create existing x509 certificates inside the `certificates` table.
You must have both private and public keys inside the storage/importer directory for this to work properly.

Both files must be in PEM format

You can specify a custom suffix for importing files in the .env file:

```
IMPORTER_X509_KEY_SUFFIX="_KEY"
IMPORTER_X509_CERT_SUFFIX="_CERT"
```

## Usage

You must pass:
- the base name of files you want to import
- public service identifier
- company id
- user id (belonging to that company)
