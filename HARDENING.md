<!-- markdownlint-disable -->

# Hardening Report: clowdhaus--aws-lambda-code-signing-action/v2.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **clowdhaus--aws-lambda-code-signing-action/v2.0.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 0e9e684..54d612b 100644
--- a/action.yml
+++ b/action.yml
@@ -1,18 +1,16 @@
 name: AWS Lambda Code Signing GitHub Action
 author: Clowd Haus, LLC
-description: GitHub action which uses AWS Code Signer to sign ✍🏼 AWS Lambda artifacts 📦 from your pipeline
+description: "GitHub action which uses AWS Code Signer to sign ✍\U0001F3FC AWS Lambda artifacts \U0001F4E6 from your pipeline"
 branding:
   icon: edit
   color: orange
-
 inputs:
   aws-region:
     description: AWS Region, e.g. us-east-2
     required: true
   client-request-token:
     description: >-
-      String that identifies the signing request. All calls after
-      the first that use this token return the same response as the first call
+      String that identifies the signing request. All calls after the first that use this token return the same response as the first call
     required: false
   source-s3-bucket:
     description: The S3 bucket that contains the object to sign
@@ -38,8 +36,7 @@ inputs:
     required: false
   rename-signed-object:
     description: >-
-      Rename the generated signed object to match the original
-      `sourceS3Key` with the `destinationS3Prefix`
+      Rename the generated signed object to match the original `sourceS3Key` with the `destinationS3Prefix`
     required: false
     default: 'true'
   wait-until-successful:
@@ -51,7 +48,6 @@ inputs:
       Maximum amount of time, in seconds, to wait for a job to complete successfully
     required: false
     default: '30'
-
 outputs:
   job-id:
     description: The ID of your signing job
@@ -59,7 +55,7 @@ outputs:
     description: The S3 key of your signed object, as created by AWS Signer
   renamed-signed-object-key:
     description: The renamed S3 key of your signed object
-
 runs:
   using: node24
   main: dist/index.js

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Notes:**

I made no changes, because the earlier patch had no security fix in it to re-apply. All it did was re-serialize the YAML: it escaped the emoji in the description as Unicode codes, joined folded description lines into one line, and removed blank lines. action.yml is a plain node24 action (main: dist/index.js) with no run steps, no uses: references, no expressions and no credentials. A search of the action for GITHUB_ACTION_REF, action_ref and GITHUB_ACTION_REPOSITORY found nothing, so the action never fetches its own code using the mirror's ref or repository name. Re-applying that formatting would change nothing.

