_** This instruction applies to SEQC versions v0.2.3+_

## Prerequisite

### Docker

Install [Docker](https://www.docker.com/get-started) version 2 (Engine version 18+).

### Python

Have Python 3 on your computer.

### AWS Credentials

Configure AWS credentials:

```bash
$ aws configure
```

Ensure the `.aws` directory (which contains your AWS credentials and configuration) is located at your home directory (e.g. `/home/john/.aws`)

Make sure your EC2 key pair file (*.pem) is NOT accessible by others. You can do this by running this command:

```bash
$ chmod 400 /path/my-key.pem
```

## How to Install

_Note that the steps described here are only tested on Mac._

Download and decompress the package:

```bash
$ export SEQC_VERSION="0.2.3-alpha.5"
$ aws s3 cp s3://dp-lab-home/software/seqc-${SEQC_VERSION}.tar.gz .
$ mkdir seqc-${SEQC_VERSION}
$ tar xzf seqc-${SEQC_VERSION}.tar.gz -C seqc-${SEQC_VERSION}
$ cd seqc-${SEQC_VERSION}
```

If you run `tree`, you should see something like this:

```bash
$ tree
.
├── config
│   └── jobs.template.yml
├── seqc-submit.sh
├── seqc_submit_mjobs.py
└── show-ami-list.sh

1 directory, 4 files
```

## How to Submit Multiple Jobs (Multiple Samples)

### Input Configuration

Jump start by duplicating the template:

```bash
$ cp config/jobs.template.yml config/jobs.yml
```

Edit `jobs.yml`:

```bash
$ nano config/jobs.yml
```

```yaml
jobs:
  - job: 1
    ami-id: ${PLACE_AMI_ID_HERE}
    platform: ten_x_v2
    user-tags: "Job:1,Project:00000,Sample:DEV_IGO_00001"
    index: s3://seqc-public/genomes/hg38_long_polya/
    barcode-files: s3://seqc-public/barcodes/ten_x_v2/flat/
    genomic-fastq: s3://seqc-public/test/ten_x_v2/genomic/
    barcode-fastq: s3://seqc-public/test/ten_x_v2/barcode/
    upload-prefix: s3://dp-lab-home/chunj/seqc-test/ten_x_v2/seqc-results/
    output-prefix: test1
    email: jaeyoung.chun@gmail.com
    star-args: "runRNGseed=0"
  - job: 2
    ami-id: ${PLACE_AMI_ID_HERE}
    platform: ten_x_v2
    user-tags: "Job:2,Project:00000,Sample:DEV_IGO_00002"
    index: s3://seqc-public/genomes/hg38_long_polya/
    barcode-files: s3://seqc-public/barcodes/ten_x_v2/flat/
    genomic-fastq: s3://seqc-public/test/ten_x_v2/genomic/
    barcode-fastq: s3://seqc-public/test/ten_x_v2/barcode/
    upload-prefix: s3://dp-lab-home/chunj/seqc-test/ten_x_v2/seqc-results/
    output-prefix: test2
    email: jaeyoung.chun@gmail.com
    star-args: "runRNGseed=0"
```

Note that you must specify which SEQC AMI (Amazon Machine Image) to use via `ami-id`. If you do not know the AMI ID, you can run `show-ami-list.sh`:

```bash
$ ./show-ami-list.sh
[
    {
        "ID": "ami-00c05bcc1ff953f45",
        "Name": "seqc-v0.2.3-alpha.4_a2"
    },
    {
        "ID": "ami-05fd54e8d80f2665f",
        "Name": "seqc-v0.2.3-alpha.5_a1"
    },
    {
        "ID": "ami-06b2e3bd75eb42ea5",
        "Name": "seqc-v0.2.3-alpha.4_a1"
    },
    {
        "ID": "ami-06f02ebe4008b12cc",
        "Name": "seqc-v0.2.3-alpha.4_a3"
    }
]
```

### Job Submission

```bash
$ python seqc_submit_mjobs.py \
    --pem ~/dpeerlab-chunj.pem \
    --config config/jobs.yml
```

