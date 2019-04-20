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
$ export SEQC_VERSION="0.2.3-alpha.4"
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
└── seqc_submit_mjobs.py

1 directory, 3 files
```

Get the docker container:

```bash
$ docker pull hisplan/seqc:0.2.3-alpha.3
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
    ami-id: ami-0d1536bccdd468056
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
    ami-id: ami-0d1536bccdd468056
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

### Job Submission

```bash
$ python seqc_submit_mjobs.py \
    --pem ~/dpeerlab-chunj.pem \
    --config config/jobs.yml
```

