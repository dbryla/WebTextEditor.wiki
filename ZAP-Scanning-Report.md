<html>
<head>
<META http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>ZAP Scanning Report</title>
</head>
<body text="#000000">
<p>
<strong>ZAP Scanning Report</strong>
</p>
<p>

</p>
<p>
<strong>Summary of Alerts</strong>
</p>
<table width="45%" border="0">
<tr bgcolor="#666666">
<td width="45%" height="24"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">Risk 
      Level</font></strong></td><td width="55%" align="center"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">Number 
      of Alerts</font></strong></td>
</tr>
<tr bgcolor="#e8e8e8">
<td><font size="2" face="Arial, Helvetica, sans-serif"><a href="#high">High</a></font></td><td align="center"><font size="2" face="Arial, Helvetica, sans-serif">0</font></td>
</tr>
<tr bgcolor="#e8e8e8">
<td><font size="2" face="Arial, Helvetica, sans-serif"><a href="#medium">Medium</a></font></td><td align="center"><font size="2" face="Arial, Helvetica, sans-serif">18</font></td>
</tr>
<tr bgcolor="#e8e8e8">
<td><font size="2" face="Arial, Helvetica, sans-serif"><a href="#low">Low</a></font></td><td align="center"><font size="2" face="Arial, Helvetica, sans-serif">63</font></td>
</tr>
<tr bgcolor="#e8e8e8">
<td><font size="2" face="Arial, Helvetica, sans-serif"><a href="#info">Informational</a></font></td><td align="center"><font size="2" face="Arial, Helvetica, sans-serif">0</font></td>
</tr>
</table>
<p></p>
<p></p>
<p>
<strong>Alert Detail</strong>
</p>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/html/textbox.html</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/KS/css/kickstart.css</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/KS/style.css</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/css/style.css</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/KS/js/kickstart.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/onlineStatusChecker.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/offline.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/utils.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/formatter.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/editor.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/rangy-core.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/messageHandler.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/rangy-selectionsaverestore.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/jquery.reveal.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/gdrive.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/simpleStorage.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/socket.io.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="orange" height="24">
<td width="20%" valign="top"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif"><a name="medium"></a>Medium (Medium)</font></strong></td><td width="80%"><strong><font color="#FFFFFF" size="2" face="Arial, Helvetica, sans-serif">X-Frame-Options Header Not Set</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/jquery-migrate-1.2.1.min.js</font></td>
</tr>
  
  
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Cookie set without HttpOnly flag</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Parameter</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">csrftoken=fJJtX2fX2GNW0UO3yxbfoAQeVkpCJTLN; expires=Thu, 02-Jun-2016 12:00:51 GMT; Max-Age=31449600; Path=/</font></td>
</tr>
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Evidence</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">csrftoken=fJJtX2fX2GNW0UO3yxbfoAQeVkpCJTLN; expires=Thu, 02-Jun-2016 12:00:51 GMT; Max-Age=31449600; Path=/</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the HttpOnly flag is set for all cookies.</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">www.owasp.org/index.php/HttpOnly</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">13</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Cross-Domain JavaScript Source File Inclusion</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The page at the following URL includes one or more script files from a third-party domain</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Parameter</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js</font></td>
</tr>
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Evidence</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure JavaScript source files are loaded from only trusted sources, and the sources can't be controlled by end users of the application</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify"></p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Cross-Domain JavaScript Source File Inclusion</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The page at the following URL includes one or more script files from a third-party domain</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Parameter</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">https://apis.google.com/js/client.js?onload=handleClientLoad</font></td>
</tr>
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Evidence</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">https://apis.google.com/js/client.js?onload=handleClientLoad</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure JavaScript source files are loaded from only trusted sources, and the sources can't be controlled by end users of the application</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify"></p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/robots.txt</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/robots.txt</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Cookie set without HttpOnly flag</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Parameter</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">csrftoken=zDehiJFbVbwbEXzHmssavLUJzYhvajLr; expires=Thu, 02-Jun-2016 12:00:51 GMT; Max-Age=31449600; Path=/</font></td>
</tr>
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Evidence</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">csrftoken=zDehiJFbVbwbEXzHmssavLUJzYhvajLr; expires=Thu, 02-Jun-2016 12:00:51 GMT; Max-Age=31449600; Path=/</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the HttpOnly flag is set for all cookies.</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">www.owasp.org/index.php/HttpOnly</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">13</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/sitemap.xml</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/sitemap.xml</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Cookie set without HttpOnly flag</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Parameter</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">csrftoken=KN3vIin5Dh2IIGXoedvxa7knZQQPcQWj; expires=Thu, 02-Jun-2016 12:00:51 GMT; Max-Age=31449600; Path=/</font></td>
</tr>
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Evidence</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">csrftoken=KN3vIin5Dh2IIGXoedvxa7knZQQPcQWj; expires=Thu, 02-Jun-2016 12:00:51 GMT; Max-Age=31449600; Path=/</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the HttpOnly flag is set for all cookies.</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">www.owasp.org/index.php/HttpOnly</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">13</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Cross-Domain JavaScript Source File Inclusion</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The page at the following URL includes one or more script files from a third-party domain</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Parameter</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js</font></td>
</tr>
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Evidence</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure JavaScript source files are loaded from only trusted sources, and the sources can't be controlled by end users of the application</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify"></p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Cross-Domain JavaScript Source File Inclusion</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The page at the following URL includes one or more script files from a third-party domain</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Parameter</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">https://apis.google.com/js/client.js?onload=handleClientLoad</font></td>
</tr>
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Evidence</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">https://apis.google.com/js/client.js?onload=handleClientLoad</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure JavaScript source files are loaded from only trusted sources, and the sources can't be controlled by end users of the application</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify"></p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Cookie set without HttpOnly flag</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/createUser/</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Parameter</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">csrftoken=ARpAp3JeOWPWLIXSkWHzOlF9l9KLhqJf; expires=Thu, 02-Jun-2016 12:00:52 GMT; Max-Age=31449600; Path=/</font></td>
</tr>
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Evidence</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">csrftoken=ARpAp3JeOWPWLIXSkWHzOlF9l9KLhqJf; expires=Thu, 02-Jun-2016 12:00:52 GMT; Max-Age=31449600; Path=/</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the HttpOnly flag is set for all cookies.</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">www.owasp.org/index.php/HttpOnly</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">13</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/createUser/</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Password Autocomplete in browser</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">AUTOCOMPLETE attribute is not disabled in HTML FORM/INPUT element containing password type input.  Passwords may be stored in browsers and retrieved.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/createUser/</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Parameter</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">input</font></td>
</tr>
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Evidence</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">&lt;input id="id_password" name="password" type="password" /&gt;</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Turn off AUTOCOMPLETE attribute in form or individual input elements containing password by using AUTOCOMPLETE='OFF'</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/library/default.asp?url=/workshop/author/forms/autocomplete_ovr.asp</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">525</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/createUser/</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Cookie set without HttpOnly flag</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/login/</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Parameter</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">csrftoken=iYldIc2OrN0mSvDjnnSZynjKs5X5Eblq; expires=Thu, 02-Jun-2016 12:00:52 GMT; Max-Age=31449600; Path=/</font></td>
</tr>
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Evidence</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">csrftoken=iYldIc2OrN0mSvDjnnSZynjKs5X5Eblq; expires=Thu, 02-Jun-2016 12:00:52 GMT; Max-Age=31449600; Path=/</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the HttpOnly flag is set for all cookies.</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">www.owasp.org/index.php/HttpOnly</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">13</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/login/</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Password Autocomplete in browser</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">AUTOCOMPLETE attribute is not disabled in HTML FORM/INPUT element containing password type input.  Passwords may be stored in browsers and retrieved.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/login/</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Parameter</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">input</font></td>
</tr>
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Evidence</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">&lt;input id="id_password" name="password" type="password" /&gt;</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Turn off AUTOCOMPLETE attribute in form or individual input elements containing password by using AUTOCOMPLETE='OFF'</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/library/default.asp?url=/workshop/author/forms/autocomplete_ovr.asp</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">525</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/login/</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Cross-Domain JavaScript Source File Inclusion</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The page at the following URL includes one or more script files from a third-party domain</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/html/textbox.html</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Parameter</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js</font></td>
</tr>
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Evidence</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure JavaScript source files are loaded from only trusted sources, and the sources can't be controlled by end users of the application</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify"></p>
</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/html/textbox.html</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/html/textbox.html</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/KS/css/kickstart.css</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/KS/css/kickstart.css</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/KS/style.css</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/KS/style.css</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/css/style.css</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/css/style.css</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/KS/js/kickstart.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/KS/js/kickstart.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/onlineStatusChecker.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/onlineStatusChecker.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/offline.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/offline.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/utils.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/utils.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/formatter.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/formatter.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/editor.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/editor.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/rangy-core.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/rangy-core.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/messageHandler.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/messageHandler.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/rangy-selectionsaverestore.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/rangy-selectionsaverestore.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/jquery.reveal.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/jquery.reveal.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/gdrive.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/gdrive.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/simpleStorage.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/simpleStorage.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/socket.io.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/socket.io.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/jquery-migrate-1.2.1.min.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/static/js/jquery-migrate-1.2.1.min.js</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Web Browser XSS Protection Not Enabled</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/upload/</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p>
<p align="justify">https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>CWE Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">933</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">14</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">X-Content-Type-Options Header Missing</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/upload/</font></td>
</tr>
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Other information</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p>
<p align="justify">If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p>
<p align="justify">https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">15</font></td>
</tr>

</table>
<p></p>
<table width="100%" border="0">
  
  
<tr bgcolor="yellow" height="24">
<a name="low"></a><td width="20%" valign="top"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Low (Medium)</font></strong></td><td width="80%"><strong><font color="#000000" size="2" face="Arial, Helvetica, sans-serif">Cookie set without HttpOnly flag</font></strong></td>
</tr>
  
  
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Description</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.</p>
</font></td>
</tr>
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">URL</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">http://localhost:8000/upload/</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Parameter</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">csrftoken=rOG1hX3xCSH0ENPkRKsWihT7gH8MsQqq; expires=Thu, 02-Jun-2016 12:00:54 GMT; Max-Age=31449600; Path=/</font></td>
</tr>
  
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%">
<blockquote>
<font size="2" face="Arial, Helvetica, sans-serif">Evidence</font>
</blockquote>
</td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">csrftoken=rOG1hX3xCSH0ENPkRKsWihT7gH8MsQqq; expires=Thu, 02-Jun-2016 12:00:54 GMT; Max-Age=31449600; Path=/</font></td>
</tr>
  
<TR vAlign="top">
<TD colspan="2"></TD>
</TR>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Solution</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">Ensure that the HttpOnly flag is set for all cookies.</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>Reference</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">
<p align="justify">www.owasp.org/index.php/HttpOnly</p>
</font></td>
</tr>
  
<tr bgcolor="#e8e8e8" valign="top">
<td width="20%"><font size="2" face="Arial, Helvetica, sans-serif">
<p>WASC Id</p>
</font></td><td width="80%"><font size="2" face="Arial, Helvetica, sans-serif">13</font></td>
</tr>

</table>
</body>
</html>
