| Innate Biometric | Sample Measured Attributes |
| :--- | :--- |
| Genetic | DNA, RNA, mDNA, HLA |
| Tissue assay | Protein composition, protein expression |
| Mass spectrometry | Chemical composition |

machine intelligence is less well described in the literature than the other domains addressed in this book, and so it is reviewed in more depth here.

Broadly speaking, security printing consists of (a) determining the manner in which data will be added to the physical object; (b) associating the data with the object, a process called encoding; and (c) recovering the data from the object, usually through decoding. As the name implies, this information is usually associated with printing. However, the technologies to provide forensic authentication have improved to the point that printing is not always required. Data creation techniques useful for printing have also proven to be useful in other, nonprinted physical and electronic-native objects such as RFID and near-field devices, and file-associated meta-data used for secure access or secure authentication of electronic information.

There are a number of different factors to consider during the planning of a security printing deployment. In this section, six main factors are considered:

+   1. Nature of encoded information
+   2. Level of image analysis
+   3. Role of person performing the authenticating
+   4. Utility of the encoded information
+   5. Extent of print variability
+   6. Complexity of the encoding

These factors are now considered sequentially.

By the nature of encoded information, we mean whether the information is encoded in overt, covert, steganographic, or forensic functionality. Overt objects are both visible and understood to contain readable information by the average person. Barcodes are perhaps the most obvious example of this, and they have blossomed as the number of mobile devices capable of capturing images of sufficient quality to be decoded has increased. However, there is no innate security in reading barcodes. The barcode may redirect your mobile device to a website that downloads a virus to your device. The barcode may otherwise direct your device to a honeypot website, which lures you into downloading rogue software. All the data on your mobile device is therefore at risk. This type of risk is not unique to barcodes; any other overt mark—serial number, graphical alphanumeric, color data mark, and so on—can be copied or readily replicated by a fraudulent agent. However, the task of fooling consumers and retailers is made easier when no variable data is used, and the overt mark is simply a—supposedly—difficult to reproduce mark such as a hologram or guilloche. Even when these cannot readily be duplicated, they can be obtained from insiders. Having the overt feature contain data allows it to be connected to on-line verification, which offers a more