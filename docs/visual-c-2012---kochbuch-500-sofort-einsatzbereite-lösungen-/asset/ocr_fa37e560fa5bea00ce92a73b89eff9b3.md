```
}
catch (UriFormatException ex)
{
    toolStripStatusLabel1.Text = ex.Message;
}
catch (WebException ex)
{
    toolStripStatusLabel2.Text = ex.Message;
}
catch (IOException ex)
{
    toolStripStatusLabel2.Text = ex.Message;
}
```

Wichtig ist das Schließen der Streams:

```
finally
{
    if (respStrm != null) respStrm.Close();
    if (fileStrm != null) fileStrm.Close();
}
}
```

Das Wesentliche kurz erklärt: Beim Herunterladen der Datei erhält das FtpWebRequest-Objekt ein FtpWebResponse-Objekt, welches über seine GetResponseStream()-Methode den Dateiinhalt als Stream bereitstellt.

# Heraufladen einer Datei per FTP

Die Methode uploadFTP benötigt als Parameter den Namen der hochzuladenden Datei, die URL, unter welcher diese Datei auf dem FTP-Server erreichbar sein soll, sowie Benutzernamen und Passwort:

```
private void uploadFTP(string fileName, string URL, string bk, string pw)
{
    FtpWebRequest req = null;
    FtpWebResponse resp = null;
    Stream reqStrm = null;
    FileStream fileStrm = null;
    try
```

Request erstellen:

```
requ = (FtpWebRequest)WebRequest.Create(URL);
requ.Credentials = new NetworkCredential(bk, pw);
```

Auszuführende Aktion festlegen

```
requ.Method = WebRequestMethods.Ftp.UploadFile;
requ.Timeout = System.Threading.Timeout.Infinite;
```