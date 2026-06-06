<p align="center">
 


**Project Status**

This repository contains a comprehensive SSDLC security analysis of JPass —
a free and open-source Java-based password manager. The project covers the full
software development lifecycle from requirements engineering and UML modeling
to vulnerability remediation and automated testing.

| | |
|---|---|
| **Course** | Secure Software Development Life Cycle (SSDLC) |


JPass is a simple, small, portable password manager application with strong
encryption. It allows you to store usernames, passwords, URLs, and generic notes
in an encrypted file protected by one master password.

* Strong encryption - AES-256-CBC algorithm (PBKDF2-HMAC-SHA-256 is used as password-based key derivation function)
* Portable - single jar file which can be carried on a USB stick
* Built-in random password generator
* Organize all your username, password, URL and notes information in one file
* Data import/export in XML format

<p align="center">
 <img src="https://raw.githubusercontent.com/gaborbata/jpass/master/resources/jpass-capture.png">
</p>

---

**Usage**

Java 8 or later is recommended to run JPass.
You can run the application from the command line by typing (the password file is optional):

    java -jar jpass-1.0.7-SNAPSHOT.jar [password_file]

For convenience, batch/shell scripts are also available for various platforms:

| **Platform** | **Script** |
|---|---|
| Windows | `jpass.bat` |
| Linux | `jpass.sh` |
| macOS | `jpass.command` |

Please make sure `PATH` or `JAVA_HOME` environment variables point to a valid Java installation.

---

**Download**

You can find the latest distribution package under the [releases](https://github.com/gaborbata/jpass/releases/latest) link.

Alternatively, for Windows, you can also download and install JPass using [scoop](https://scoop.sh/):

    scoop bucket add extras
    scoop install jpass

For Linux, JPass is not available in a standard software package,
but you can install it into `/opt/jpass` via the `install.sh` shell script (experimental).

---

**How to Compile**

* Gradle: `gradle clean build` (preferred)
* Maven: `mvn clean package`

---

**Configuration**

Default configurations can be overridden in `jpass.properties` file:

| **Configuration Key** | **Value Type** | **Default Value** |
|---|---|---|
| `ui.theme.dark.mode.enabled` | boolean | `false` |
| `clear.clipboard.on.exit.enabled` | boolean | `false` |
| `default.password.generation.length` | integer | `14` |
| `date.format` | string | `yyyy-MM-dd` |
| `entry.details` | list | `TITLE,MODIFIED` |
| `file.chooser.directory` | string | `./` |
| `language.languageSetting` | string | `en-US` |

Each configuration property can be overridden by system properties,
with the `jpass.` key prefix, e.g.

    java -Djpass.entry.details=TITLE -jar jpass-1.0.7-SNAPSHOT.jar

---

**SSDLC Project Coverage**

| **Phase** | **Details** |
|---|---|
| Requirements Engineering | Software Requirements Specification (IEEE standard) |
| UML Modeling | Use Case, Class, Sequence, Activity, Architecture diagrams |
| Security Analysis | 12 vulnerabilities identified and fully remediated |
| Automated Testing | 146 JUnit test cases covering all core components |

---

**Vulnerabilities Identified & Fixed**

| **#** | **Vulnerability** | **Severity** | **Status** |
|---|---|---|---|
| 1 | No Password Strength Enforcement | Critical | Fixed |
| 2 | Unsalted SHA-256 Key Derivation | Critical | Fixed |
| 3 | Plaintext Passwords Stored in Memory | Critical | Fixed |
| 4 | Insecure PRNG Fallback (java.util.Random) | High | Fixed |
| 5 | No Clipboard Auto-Clear | High | Fixed |
| 6 | No Session Lockout After Failed Attempts | High | Fixed |
| 7 | ZIP Bomb / Memory Exhaustion Attack | High | Fixed |
| 8 | Padding Oracle Attack via Decrypt-Before-Verify | High | Fixed |
| 9 | Plaintext XML Export with No Warning | Medium | Fixed |
| 10 | No HMAC — Encrypted Files Had No Integrity Check | Medium | Fixed |
| 11 | Unchecked Array Lengths in AES/CBC Layer | Medium | Fixed |
| 12 | No AES Key Length Guard | Medium | Fixed |

---

**Security Improvements**

| **Area** | **Before** | **After** |
|---|---|---|
| Password Strength | Any password accepted | zxcvbn4j enforced — score 3+ required |
| Key Derivation | Unsalted SHA-256 x1000 | PBKDF2-HMAC-SHA256, 310,000 iterations, 128-bit salt |
| Memory Safety | Passwords stored as String | char[] with Arrays.fill() wipe after use |
| Random Number Generation | java.util.Random fallback | SecureRandom only — no fallback |
| Clipboard | Password stays indefinitely | Auto-cleared after 30 seconds |
| Session Security | No lockout | 30-second lockout after 3 failed attempts |
| File Integrity | No integrity check | HMAC-SHA256 encrypt-then-MAC |
| Export Warning | Generic warning only | Must type "I UNDERSTAND" for plaintext export |

---

**JUnit Test Coverage**

| **Test Class** | **What It Tests** |
|---|---|
| CbcTest | Basic CBC encrypt/decrypt flow on small data |
| Aes256Test | AES-256 correctness using FIPS 197 official test vectors |
| CryptIOStreamTest | Full stream-level encrypt/decrypt pipeline |
| DataModelTest | Vault clear — password null after clear |
| EntriesRepositoryTest | Encrypted file read/write with correct password |
| JPassStreamTest | Stream write and read back with same key |
| UiComponentTest | Default password field copy disabled |
| CryptUtilsTest | SHA-256 hash matches known expected value |
| StringUtilsTest | Null string input returns null — no crash |
| EntryTest | New Entry object — all fields null by default |
| XmlConverterTest | Write then read round-trip — entry data preserved |
| **Total** | **146 automated test cases** |

---

**Architecture Overview**

| **Layer** | **Components** |
|---|---|
| Presentation Layer | JPassFrame, SearchPanel, EntryDetailsTable, Dialogs |
| Application Logic Layer | EntryHelper, FileHelper, MenuActionType |
| Data Layer | DataModel (Singleton), EntriesRepository |
| Security Layer | JPassInputStream, CryptInputStream, CryptOutputStream, CryptUtils |
| Serialization Layer | GZIP Streams, XmlConverter → Encrypted .jpass file |

---

**UML Diagrams Produced**

| **Diagram** | **Purpose** |
|---|---|
| Use Case Diagram | User interactions — authentication, credential management, password generation |
| Architecture Diagram | Layered design — Swing GUI, business logic, crypto, storage |
| Activity Diagram | Workflow and decision logic within key JPass processes |
| Class Diagram | Structural relationships between core components |
| Sequence Diagram | Behavioral flow of key operations |

---

**License**

Academic project — all documentation is original work produced by the team.
Original JPass source: github.com/gaborbata/jpass — MIT License.
