# Area Converter / محوّل المساحة

A small offline browser tool for converting square metres (m²) and square feet (ft²). The interface has English and Arabic labels.

## Quick start
On the repository page choose Code → Download ZIP, extract the archive, and open `index.html` in a modern browser with JavaScript enabled. No installation, dependency or server is needed.

Enter a non-negative area and choose a direction. The result updates as you type or change direction.

## طريقة الاستخدام
نزّل المشروع من زر Code كملف ZIP، وفك الضغط، ثم افتح ملف `index.html` في متصفح حديث. أدخل مساحة غير سالبة واختر اتجاه التحويل. تعمل الأداة دون اتصال بعد تنزيلها.

## Calculation and limits
The converter uses 1 m² = 10.7639104167 ft² and divides by the same factor in reverse. Ordinary results are shown to four decimal places. JavaScript floating-point and rounding limits apply; very large values may appear in exponential form or be rejected. Only these two units are supported.

The app calculates locally and does not send entered values to a server.

## Manual checks
Open `index.html`: 1 m² should produce 10.7639 ft²; 1 ft² should produce 0.0929 m²; 0 should produce 0.0000. An empty or negative input should prompt for a non-negative area. Changing direction after entering a value should update the result.

## Contributing
Bug reports and suggestions are welcome. For a bug, include the browser, reproduction steps, and expected and actual results. For a change, fork the repository, make a focused change, run the checks above, and open a pull request explaining what changed and how it was tested.

Possible contributions include automated tests, more units and improved language accessibility. Please preserve offline use.

## License and provenance
MIT licensed; see [LICENSE](LICENSE). The initial implementation and documentation were created with AI assistance.
