# OMPS case labels

A single web page that prints Code 128 case barcodes and medication syringe labels on Zebra printers.

- Prints over Bluetooth (Chrome or Edge), through Zebra Browser Print, or with the regular print window. Labels can also be saved as PNG files.
- A checklist link can fill in the case ID by adding it after `#`. The browser never sends that part to the web server.
- Case IDs are never saved. Only printer settings, initials and the names of added medications are kept, on the device itself.

Never commit case IDs or patient information to this repository.
