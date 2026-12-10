Version history of the VADR versions, models and options GenBank has used to
automatically process norovirus, dengue virus and COX1 submissions.

## <a name="versions"> Version history for GenBank submission processing

Dates below are **deployment dates** (when the build became live for GenBank
submission processing), which are not always the date the build was made.
A row appears whenever the VADR version, the models version, or the
command-line options changed for that virus. Where the options did not change
from the row above, the cell reads *no change*.

### Norovirus

|date            | vadr version | models version | command-line options | notes |
|----------------|--------------|----------------|----------------------|-------|
|Jun 22, 2020    | ***[1.1](https://github.com/NLM-DIR/vadr/tree/vadr-1.1)*** | ***[1.1-1](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/1.1-1/)*** | `--group Norovirus` | | <a name="noro-build230"></a>
|Jul 28, 2020    | ***[1.1.1](https://github.com/NLM-DIR/vadr/tree/vadr-1.1.1)*** | 1.1-1 | no change | | <a name="noro-build275"></a>
|Dec 3,  2020    | ***[1.1.2](https://github.com/NLM-DIR/vadr/tree/vadr-1.1.2)*** | 1.1-1 | ***`--group Norovirus --nomisc --noprotid`*** | | <a name="noro-build307"></a>
|Feb 19, 2021    | ***[1.1.3](https://github.com/NLM-DIR/vadr/tree/vadr-1.1.3)*** | 1.1-1 | no change | | <a name="noro-build351"></a>
|Apr 13, 2021    | ***[1.2](https://github.com/NLM-DIR/vadr/tree/vadr-1.2)*** | ***[calici-1.2-1](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/caliciviridae/1.2-1/)*** | no change | | <a name="noro-build393"></a>
|Aug 5,  2021    | ***[1.3](https://github.com/NLM-DIR/vadr/tree/vadr-1.3)*** | calici-1.2-1 | ***`--split --cpu 1 --group Norovirus --nomisc --noprotid`*** | | <a name="noro-build454"></a>
|Dec 23, 2021    | ***[1.4](https://github.com/NLM-DIR/vadr/tree/vadr-1.4)*** | calici-1.2-1 | no change | | <a name="noro-build520"></a>
|Jan 11, 2022    | ***[1.4.1](https://github.com/NLM-DIR/vadr/tree/vadr-1.4.1)*** | calici-1.2-1 | no change | | <a name="noro-build526"></a>
|Jul 11, 2022    | ***[1.4.2](https://github.com/NLM-DIR/vadr/tree/vadr-1.4.2)*** | calici-1.2-1 | no change | | <a name="noro-build561"></a>
|May 15, 2024    | ***[1.6.3](https://github.com/NLM-DIR/vadr/tree/vadr-1.6.3)*** | calici-1.2-1 | ***adds `-r`*** | | <a name="noro-build651"></a>
|March 12, 2026  | ***[1.7](https://github.com/NLM-DIR/vadr/tree/vadr-1.7)*** | calici-1.2-1 | no change | | <a name="noro-build688"></a>
|Sep 3, 2026     | 1.7 | ***[calici-1.7-2](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/caliciviridae/1.7-2/)*** | no change | | <a name="noro-build697"></a>
|Oct 8, 2026     | ***[1.7.3](https://github.com/NLM-DIR/vadr/tree/vadr-1.7.3)*** | calici-1.7-2 | no change | | <a name="noro-build709"></a>

### Dengue

|date            | vadr version | models version | command-line options | notes |
|----------------|--------------|----------------|----------------------|-------|
|Jun 22, 2020    | ***1.1*** | ***1.1-1*** | `--group Dengue` | | <a name="dengue-build230"></a>
|Jul 28, 2020    | ***1.1.1*** | 1.1-1 | no change | | <a name="dengue-build275"></a>
|Dec 3,  2020    | ***1.1.2*** | 1.1-1 | ***`--group Dengue --nomisc --noprotid`*** | | <a name="dengue-build307"></a>
|Feb 19, 2021    | ***1.1.3*** | 1.1-1 | no change | | <a name="dengue-build351"></a>
|Apr 13, 2021    | ***1.2*** | ***[flavi-1.2-1](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/flaviviridae/1.2-1/)*** | ***adds `--mkey flavi`*** | | <a name="dengue-build393"></a>
|Aug 5,  2021    | ***1.3*** | flavi-1.2-1 | ***adds `--split --cpu 1`*** | | <a name="dengue-build454"></a>
|Dec 23, 2021    | ***1.4*** | flavi-1.2-1 | no change | | <a name="dengue-build520"></a>
|Jan 11, 2022    | ***1.4.1*** | flavi-1.2-1 | no change | | <a name="dengue-build526"></a>
|Jul 11, 2022    | ***1.4.2*** | flavi-1.2-1 | no change | | <a name="dengue-build561"></a>
|May 15, 2024    | ***1.6.3*** | flavi-1.2-1 | ***adds `-r`*** | | <a name="dengue-build651"></a>
|March 12, 2026  | ***1.7*** | flavi-1.2-1 | no change | | <a name="dengue-build688"></a>
|Oct 8, 2026     | ***1.7.3*** | flavi-1.2-1 | no change | | <a name="dengue-build709"></a>

### COX1

|date            | vadr version | models version | command-line options | notes |
|----------------|--------------|----------------|----------------------|-------|
|Jun 22, 2020    | ***1.1*** | ***cox1-1.1-1*** | `--xmaxdel 3 --xmaxins 3 --xlongest --mkey cox1 --alt_pass lowcovrg --alt_fail fsthicnf,fstlocnf --fstlowthr 0.0 --nomisc` | | <a name="cox1-build230"></a>
|Jul 28, 2020    | ***1.1.1*** | cox1-1.1-1 | no change | | <a name="cox1-build275"></a>
|Dec 3,  2020    | ***1.1.2*** | ***cox1-1.1-4*** | ***adds `--fstminnt 5 --noprotid --xsub $VADRMODELDIR/cox1-1.1-4.phy.xsub`*** | | <a name="cox1-build307"></a>
|Feb 19, 2021    | ***1.1.3*** | cox1-1.1-4 | no change | | <a name="cox1-build351"></a>
|Apr 13, 2021    | ***1.2*** | ***cox1-1.2-1*** | ***`--xsub` path now `cox1.phy.xsub`*** | | <a name="cox1-build393"></a>
|Aug 5,  2021    | ***1.3*** | cox1-1.2-1 | ***adds `--split --cpu 4`; frameshift alerts become `fstlocfi,fstlocf5,fstlocf3` with `--fstminnti/5/3 5`*** | | <a name="cox1-build454"></a>
|Dec 23, 2021    | ***1.4*** | cox1-1.2-1 | ***frameshift alerts collapse to `fstlocfi,fstlocft` with `--fstminnti/--fstminntt 5`*** | | <a name="cox1-build520"></a>
|Jan 11, 2022    | ***1.4.1*** | cox1-1.2-1 | no change | | <a name="cox1-build526"></a>
|Jul 11, 2022    | ***1.4.2*** | cox1-1.2-1 | no change | | <a name="cox1-build561"></a>
|May 15, 2024    | ***1.6.3*** | ***cox1-1.2-2*** | ***drops `--xlongest`; adds `-r --noflank`*** | | <a name="cox1-build651"></a>
|March 12, 2026  | ***1.7*** | cox1-1.2-2 | no change | | <a name="cox1-build688"></a>
|Oct 8, 2026     | ***1.7.3*** | cox1-1.2-2 | no change | | <a name="cox1-build709"></a>
