# Third-party components in Manusail 1.0.0

Third-party components retain their own licenses and copyright notices. Their licenses take precedence over the Manusail agreement for the components they cover.

## Source downloads

All four archives are available from the [1.0.0 release](https://github.com/OrganicMachines-dev/Manusail-releases/releases/tag/1.0.0). You can install Manusail without downloading them.

| Archive | Contents |
| --- | --- |
| [Third-party notices and sources](https://github.com/OrganicMachines-dev/Manusail-releases/releases/download/1.0.0/Manusail-1.0.0-OSS.zip) | License texts, attributions, JVM and EPUBCheck inventories, and sources for the components listed below |
| [LanguageTool 6.8](https://github.com/OrganicMachines-dev/Manusail-releases/releases/download/1.0.0/LanguageTool-6.8.tar.gz) | Source code and build files for the language checker |
| [OpenJDK 25.0.5+8](https://github.com/OrganicMachines-dev/Manusail-releases/releases/download/1.0.0/OpenJDK25U-jdk-sources_25.0.5_8.tar.gz) | Java runtime sources for macOS |
| [OpenJDK 25.0.5.1+2](https://github.com/OrganicMachines-dev/Manusail-releases/releases/download/1.0.0/OpenJDK25U-jdk-sources_25.0.5.1_2.tar.gz) | Java runtime sources for Windows |

## Language checking

| Component | Terms and source locations |
| --- | --- |
| [LanguageTool 6.8](https://github.com/languagetool-org/languagetool/tree/v6.8) | LGPL 2.1 or later. Manusail includes `languagetool-core`, `language-en` and `language-pl`. The `language-de`, `language-es`, `language-fr` and `language-pt` modules are separate downloads. |
| [english-pos-dict 0.6](https://github.com/languagetool-org/english-pos-dict/tree/2c68994244eba9f54a0b561b9213c60c6cbf9c6c) | LGPL 2.1. The OSS archive includes the source data. |
| [OpenRegex 1.1.1](https://github.com/knowitall/openregex/tree/v1.1.1) | LGPL 3.0. The OSS archive includes source code and the build script. |
| [Hunspell for Java 2.1.2](https://gitlab.com/dumonts/hunspell-java) | The Java bindings use Apache 2.0. Native [Hunspell](https://github.com/hunspell/hunspell/tree/1180421f50f211984211e968eb6801ffd3390b8f) is available under MPL 1.1, GPL or LGPL. The OSS archive includes the native submodule referenced by the bindings project. |
| JNA and JNA Platform 5.12.1 | Available under LGPL 2.1 or later or Apache 2.0. This distribution uses Apache 2.0. |

Dictionaries and datasets may have separate terms. The Polish Hunspell dictionary offers GPL, LGPL, MPL and CC ShareAlike options. PoliMorf data uses a BSD-style license. See the README files in the module resources and the `notices` directory in the OSS archive.

## Other components

- OpenJDK 25 uses GPL 2 with the Classpath Exception for designated files. See the runtime’s `legal` directory for license texts, exceptions and notices.
- `javax.activation-api` 1.2.0, `javax.annotation-api` 1.3.2, `jaxb-api` 2.3.1 and `com.sun.xml.bind:jaxb-core` 2.3.0.1 offer CDDL or GPL 2 with the Classpath Exception. This distribution uses CDDL. See `sources` in the OSS archive.
- EPUBCheck 5.4.0 includes Saxon-HE 11.4 (MPL 2.0). See `sources` for the Saxon-HE code and `epubcheck.txt` for the validator’s library inventory.
- Kotlin, Compose Multiplatform, AndroidX, Ktor and Apache PDFBox use Apache 2.0. The JVM inventories reflect project metadata and the packaged files.
- See `licenses` for font and hyphenation licenses. This distribution uses the MIT option for Polish hyphenation patterns.
- The separately downloaded llama.cpp engine uses MIT. AI models and additional runtime packages are subject to their providers’ terms.

## Replacing LGPL libraries

You may modify the combined work for your own use, replace LGPL libraries with compatible versions and reverse engineer the combined work to debug those changes.

1. Close Manusail and work on a copy of the installation.
2. Locate `app` on Windows or `Manusail.app/Contents/app` on macOS.
3. Replace the relevant JAR with an interface-compatible version. Keep the filename listed in `Manusail.cfg`. Changing the package may invalidate its signature.
4. Alternatively, launch `manusail.app.MainKt` with JDK 25 using the classpath and options in the configuration file. Keep the original files so you can restore the installation.
