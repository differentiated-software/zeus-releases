# Zeus

**Zeus files your downloaded and scanned PDFs and generates custom reports and charts.**

Zeus is an app for the Mac. You download or scan a PDF, for example a bank statement or a bill. Zeus reads the PDF, gives it a clear name, makes it smaller, locks it with your password, and moves it to the correct folder.

**Example**

1. You download a bank statement. Its name is “eStatement_8841.pdf”.
2. Zeus finds the name of the bank and the date in the PDF.
3. Zeus files the PDF in your bank folder as “20261130_statement_bank savings.pdf”.

You choose the folder and the form of the name.

**Status:** the present version is 0.9.0, a test version. Zeus is not on sale yet.

## What Zeus does for you

1. **Zeus files each PDF.** You make one rule for each source of PDFs, for example your bank. The rule tells Zeus how to recognize the PDF, where to file it, and what to name it. Zeus then files each new PDF from that source.
2. **Zeus shows you what you did not open.** After Zeus files a PDF, Zeus asks if you want to open it. If you do not, the PDF goes on the Actionable PDFs list. A bill that you did not open stays on this list, so you can find it.
3. **Zeus generates custom reports and charts.** Zeus takes numbers from your PDFs and puts them in custom tables and charts. For example, a table or chart can show the closing balance of each bank account for a prescribed period. You choose the accounts, the values, and the period. You can copy or print the report.
4. **Zeus checks the numbers.** Zeus checks that each number is in the PDF. Zeus also checks that the numbers of each statement add up. If they do not, the report shows you the discrepancy. When a value must be calculated, Zeus does the math, not the AI.
5. **Zeus protects your PDFs.** Zeus locks each PDF that it files with your password and 256-bit AES encryption. You can turn this off.
6. **Zeus makes your PDFs smaller.** Smaller PDFs use less space on your Mac.
7. **Zeus reads scans.** When a PDF is a picture of a page, Zeus recognizes the text on your Mac.
8. **Zeus makes a copy to share.** For the sources that you choose, Zeus also saves a copy with no password. You can attach this copy to an email.
9. **Zeus keeps a record.** You can see every PDF that Zeus filed, the time that you saved, and the cost of the AI.

## What you need

1. A Mac with Apple silicon (M1 or later) and macOS 26 or later.
2. An AI service. Zeus uses AI to find the dates and the numbers in your PDFs. You have two choices:
   - a. **A service on the internet:** Anthropic, DeepSeek, Google, Groq, Mistral, OpenAI, OpenRouter, or xAI. You need an API key, which is a password that lets Zeus use the service. Zeus shows you how to get one.
   - b. **Ollama, on your Mac:** Ollama is free and needs no API key.

**What the AI costs:** you pay the AI service, not Zeus. With “Claude Haiku 5.5”, the model that Zeus suggests, 100 PDFs cost about USD 0.03 to file. Reports cost extra, because Zeus reads the PDFs again to get the numbers. Zeus shows you the cost.

## Your privacy

1. **What leaves your Mac:**
   - a. The AI service that you choose gets the text of each PDF that Zeus reads. For some scans, the service also gets a picture of one page. Read the privacy rules of the service before you choose it.
   - b. Three websites give Zeus public information: frankfurter.dev gives exchange rates, github.com gives new versions of Zeus, and models.dev gives the prices of the AI models. They get no text and no amounts from your PDFs.
   - c. The maker of Zeus gets nothing.
2. **With Ollama,** the text of your PDFs does not leave your Mac.
3. **What stays on your Mac:** your PDFs, the lists, and the reports. Your password and your API key are in your keychain, which macOS encrypts.

## Install Zeus

1. Double-click the zip file that you downloaded, then drag Zeus to your “Applications” folder.
2. Open Zeus. macOS shows a warning, because this test version is not registered with Apple. Close the warning.
3. Go to Apple menu > System Settings > Privacy & Security > Security, then click Open Anyway. Enter your login password, then click OK. The Open Anyway button shows for about one hour after step 2.

**Before you open Zeus:** Zeus starts to watch your “Downloads” folder immediately. Until you add a rule, each new PDF stays there, and Zeus asks you to add rules. After you add a rule, Zeus moves each PDF that matches no rule to your “Desktop”. To stop this, turn off Process PDFs Added to the Watched Folder in Settings > General.

## Set up Zeus

1. In Settings > General, choose the Watched Folder. This is the folder where your PDFs arrive.
2. In the same place, choose the AI service and the model. If you need an API key, click Get API Key….
3. In the same place, set your PDF password. **Keep a copy of this password in a safe place.** Without the password, nobody can open the PDFs that Zeus locks.
4. In PDF Filing > Rules, add a rule for each source of PDFs. The Rules Guide helps you.
5. In Settings > Permissions, allow the items that you want:
   - a. **Files and Folders:** Zeus needs this to read and file your PDFs.
   - b. **Notifications:** Zeus tells you what it filed, and when there is a problem.
   - c. **Device Control and Data Access** (its name is Accessibility in macOS 26): Zeus can enter your PDF password for you, and can see when you open a PDF that is on the Actionable PDFs list.
   - d. **Open at Login:** Zeus opens when you log in to your Mac.
6. Put a PDF in the Watched Folder. Zeus files the PDF, then asks if you want to open it.

For the full steps, go to Help > Zeus Help and read Start here.

## Questions

**What happens to a PDF that has no rule?** Zeus moves the PDF to a separate folder that you choose. Zeus does not change its name. You can turn this off.

**What happens if two PDFs have the same name?** Zeus asks you what to do. Zeus does not replace the first PDF.

**Can I open my PDFs without Zeus?** Yes. They are normal PDFs in normal folders. You can open them in Preview or another PDF app with your password.

**What happens to my PDFs if I remove Zeus?** Nothing. Zeus never removes the PDFs that it filed.

**Does Zeus update itself?** Yes. Zeus checks for new versions, and installs one only after you click Install Update.

## Remove Zeus

In Zeus, go to Licenses, Uninstall, and Updates > Uninstall, then do the steps on the page. The page shows you everything that Zeus added to your Mac. Zeus removes its own files, and the passwords and keys that it added to your keychain. Your PDFs stay.

## Get help

Go to Help > Zeus Help first. If you still have a problem, open an issue in this repository, and give:

1. What you did, what you expected, and what happened.
2. A picture of the window. To make one, press Shift-Command-5. Hide your private information first.
3. The version of Zeus and the version of macOS. The version of Zeus is in Zeus > About Zeus.

## Licenses

Zeus does not have its own license yet. Zeus includes five other products: HarfBuzz (MIT-style license), qpdf (Apache License 2.0), OpenSSL (Apache License 2.0), libjpeg-turbo (BSD-style and IJG licenses), and Sparkle (MIT, BSD-style, and zlib-style licenses). You can read their licenses in Zeus, on the Licenses page.
