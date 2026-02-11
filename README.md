Source Code from

https://cgv.cs.nthu.edu.tw/projects/Recreational_Graphics/Halftone_QRCodes

Mirrored here for accessability and reference. It was a small dig to figure out where the code for this was hosted. Links for "here" such as in a quote below are broken. I dug through the school's website to find the source code.

According to https://backdrifting.net/post/016_halftone_qr, "this approach several steps further, and repeatedly perturb the dithered image to get a result that both looks better and scans more reliably. They also create an “importance matrix” to help determine which features of the image are most critical and should be prioritized in the QR rendering."

As far as I can tell, most halftone QR codes implementations such as https://nythrox.github.io/halftone-qrcode/ do not implement this approach as far as I can tell. To quote the the backdrifting.net author, "Their code can be found here, but be warned that it’s a mess of C++ with Boost written for Microsoft’s Visual Studio on Windows, and I haven’t gotten it running. While their enhancements yield a marked improvement in image quality, I wish to forgo the tremendous complexity increase necessarily to implement them."