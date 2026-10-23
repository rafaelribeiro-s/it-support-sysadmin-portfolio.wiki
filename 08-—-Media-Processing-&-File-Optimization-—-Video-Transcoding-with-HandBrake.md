# 📋 Case Study: Media Processing & File Optimization — Video Transcoding with HandBrake

---

## 🏢 Enterprise Environment Context

* **Company Name:** NexaCorp Solutions Ltd.
* **Industry:** IT Services and Digital Operations
* **Ticket ID:** `SR-808014`
* **Department:** IT Support & Systems Administration
* **Requester:** Community Outreach & Training Department

### Business Context

NexaCorp Solutions Ltd. requires a standardized approach to preparing digital media assets for internal presentations, educational activities, and online distribution.

The Community Outreach & Training Department is organizing a community health workshop and has collected several informational videos in different file formats, including MOV and MKV. These files must be prepared for use with presentation equipment and a website intended to make educational resources available to workshop participants.

Differences in video containers, encoding settings, and playback support can create compatibility issues when media files are transferred between devices and applications. Maintaining multiple formats can also complicate the preparation and distribution of educational materials.

To address these requirements, the IT Support department has requested a controlled video transcoding procedure using HandBrake. The objective is to convert the selected source video into an MP4 output using an appropriate video encoder and quality configuration.

The proposed workflow uses **MP4 as the output container, H.264 (x264) as the video encoder, and Constant Quality RF 22** as the initial encoding setting. Resolution and frame rate settings must be reviewed before encoding to ensure that the output is suitable for its intended use.

After conversion, the resulting file must be located and inspected to confirm that it was generated successfully and can be opened in a compatible media player.

This case study represents a simulated enterprise IT support assignment created for educational and portfolio purposes. It does not represent an actual production change or a real corporate service request.

---

## 👤 Employee Profile

* **Full Name:** Rafael Ribeiro
* **Username:** `r.ribeiro`
* **Employee ID:** Not assigned
* **Job Title:** IT Support & Systems Administrator
* **Department:** IT Support & System Administration
* **Assigned Workstation:** Windows 11 workstation

---

## 🛠️ IT Support Assignment

* **Assigned Analyst:** Rafael Ribeiro
* **Role:** IT Support & Systems Administrator
* **Assignment Type:** Video Format Conversion and Media Compatibility
* **Ticket Reference:** `ST-808014`

### Assignment Description
The assigned technician must prepare a source video for distribution by using HandBrake to configure and perform a video transcoding operation.

The source material may be provided in a container format such as MOV or MKV. The technician must identify the intended source file, inspect the available media properties, configure the output format, and select suitable encoding settings for the intended playback environment.

The demonstrated configuration uses MP4 as the destination container and H.264 (x264) as the video encoder. Constant Quality RF 22 is used as the initial quality setting, while the resolution limit and frame rate are reviewed before encoding.

The assignment includes the following responsibilities:

1. Verify that HandBrake is installed and launches successfully on the workstation.
2. Identify the source video file and confirm that the correct file has been selected.
3. Inspect the available source properties, including the filename, format, duration, resolution, and frame rate where available.
4. Select MP4 as the output container in the Summary tab.
5. Configure H.264 (x264) as the video encoder in the Video tab.
6. Select Constant Quality RF 22 as the initial encoding configuration and understand its relationship to quality and output file size.
7. Review the resolution limit, scaling dimensions, aspect ratio, and frame rate before encoding.
8. Define the output filename and destination path.
9. Start the encoding process and monitor its progress until completion.
10. Locate the generated output file and verify that it exists at the intended destination.
11. Inspect the resulting file properties and confirm basic playback functionality.
12. Record the actual output dimensions, file size, and other relevant properties where available.
13. Capture and organize screenshots documenting the configuration, encoding process, and final result.
14. Document any configuration differences, conversion errors, troubleshooting observations, and limitations.

The technician must preserve the original source file until the converted output has been validated. The source should not be overwritten or deleted as part of the standard procedure.

The selected encoding configuration must be appropriate for the intended playback environment. Although MP4 and H.264 provide broad compatibility, the resulting file must still be checked against the actual requirements of the presentation equipment or online platform.

The implementation is limited to local video transcoding and basic output validation. It does not include deployment of an enterprise media processing pipeline, automated conversion services, or a production streaming platform.

---

## 📩 Help Desk Ticket Description

* **Ticket:** `SR-808014`
* **Subject:** Media Processing — Video Format Conversion and Output Validation
* **Priority:** Normal

### Request

> The Community Outreach & Training Department is preparing informational videos for a community health workshop. The source materials include videos in different formats, including MOV and MKV, and must be prepared for use with presentation equipment and an online resource platform.
> 
> IT Support is requested to use HandBrake to convert the selected source video into MP4 using an appropriate video encoding configuration.
> 
> The technician must inspect the source file, configure the output container and video encoder, review the quality and resolution settings, and define an appropriate output destination.
> 
> The conversion must be executed and the resulting file inspected to confirm that it was generated successfully and can be opened in a compatible media player.
> 
> The procedure must include relevant configuration details, basic output validation, and evidence documenting the source selection, encoding settings, conversion process, and final output.
> 
> The original source file must be retained until the converted output has been validated. Any conversion errors, unexpected output properties, or compatibility limitations must be recorded in the final documentation.

---

## 🎯 Key Technical Objectives for the Lab

The purpose of this lab is to demonstrate a structured video transcoding workflow using HandBrake, including source identification, output container selection, encoder configuration, resolution management, encoding execution, and media validation.

The following objectives must be completed:

1. Install or verify the availability of HandBrake on the selected workstation.
2. Identify and load the intended source video into the application.
3. Inspect the source media properties available in HandBrake.
4. Configure MP4 as the output container and understand its role in media compatibility.
5. Select H.264 (x264) as the demonstrated video encoder.
6. Configure Constant Quality RF 22 as the initial encoding target and document any deviations.
7. Review resolution, scaling, aspect ratio, and frame rate settings.
8. Define an appropriate output filename and destination path.
9. Execute the encoding process and record its completion status.
10. Locate the resulting MP4 file and inspect its relevant properties.
11. Verify that the output can be opened and played in a compatible media player.
12. Compare source and output file sizes where the necessary measurements are available.
13. Capture and organize evidence documenting the initial configuration, encoding settings, conversion process, and final output.
14. Identify relevant compatibility risks, troubleshooting scenarios, and lessons learned.

The objectives focus on a single-file transcoding workflow. Batch processing, automated encoding, advanced video quality benchmarking, and enterprise media pipeline implementation are outside the scope of this exercise.

---

## 🧪 Lab Environment

The lab is performed on a workstation running Windows 11 environment using HandBrake for video transcoding.

The practical exercise follows the graphical application workflow described in the training activity. The source video and output destination are selected through the HandBrake interface.

### Workstation and Application Configuration

| **Component** | **Configuration** |
|:---:|:---:|
| Operating System | Windows 11 |
| Application | HandBrake |
| Application Source | Official HandBrake website |
| Application URL | https://handbrake.fr/
| Task Type | Video transcoding and media optimization |
| Source Container Examples | MOV, MKV, or another supported input format |
| Output Container | MP4 |
| Video Encoder | H.264 (x264) |
| Encoding mode | Constant Quality |
| Initial RF Setting | 22 |
| Resolution Limit | 1080p HD |
| Example Scaled Dimensions | 1280 x 720 |
| Example Aspect Ratio | 16:9 |
| Example Frame Rate | 30 FPS |
| Encoding Method | HandBrake graphical user interface | 
| Validation Method | File properties and playback verification |

The table records the intended laboratory configuration. The operating system used, HandBrake version, actual source filename, source properties, output destination, and final output measurements must be recorded from the practical exercise rather than assumed.

The example dimensions of 1280 × 720 and frame rate of 30 FPS describe the training configuration. They are not guaranteed output values for every source video.

### Initial Media Assessment

Before encoding, the technician must identify the selected source video and review the properties available through HandBrake.

The initial assessment should record the following information where available:

| **Property** | **Value to Record** |
|:---:|:---:|
| Source Filename | Actual source filename |
| Source Format or Container | Actual source format |
| Source File Size | Size reported by operating system |
| Source Duration | Duration reported by the application or media properties |
| Source Resolution | Actual source dimensions |
| Source Frame Rate | Actual source frame rate |
| Source Location | Directory containing the original video |
| HandBrake Version | Installed application version |
| Output Destination | Planned output directory and filename |

The source file must be accessible and readable by HandBrake before the conversion process begins.

The original file should remain unchanged throughout the exercise. If the selected source cannot be opened, the technician must investigate the file path, file accessibility, source integrity, and supported input format before proceeding.

The source properties provide a baseline for evaluating the resulting output. Any differences in resolution, frame rate, duration, or file size must be interpreted in the context of the selected encoding settings and the intended use of the converted video.

### Planned Encoding Configuration

The initial encoding configuration follows the settings demonstrated in the training activity.

| **Setting** | **Planned Value** | **Purpose** |
|:---:|:---:|:---:|
| Format | MP4 | Provide a widely supported output container |
| Video Encoder | H.265(x264) | Balance compatibility and encoding efficiency |
| Quality Mode | Constant Quality | Use quality-oriented encoding rather than a fixed target bitrate |
| RF Value | 22 | Establish the initial quality setting |
| Resolution Limit | 1080p HD | Limit the maximum output resolution when applicable |
| Scaled Dimension | 1280 x 720 in the demonstrated example | Produce a 720p output in that configuration |
| Frame Rate | 30 FPS in the demonstrated example | Define the example output frame rate |
| Destination | User-selected directory | Control output storage location |

These values establish the intended starting configuration, not a universal encoding profile.

The final resolution depends on the source dimensions and scaling behavior. The output frame rate depends on the selected frame rate mode and the source properties. Constant Quality RF 22 does not define a fixed bitrate or guarantee a particular output size.

### Technical Considerations

#### Container and codec selection

MP4 is the output container, while H.264 (x264) is the video encoder. Both must be selected and reviewed because container compatibility and codec compatibility are related but distinct considerations.

#### Quality and compression

Constant Quality encoding adjusts the amount of compression according to the complexity of the source video. A lower RF value generally produces higher quality and larger output files, while a higher RF value generally produces smaller files with greater quality loss.

#### Resolution and scaling

The 1080p resolution limit specifies a maximum output resolution rather than requiring the output to be exactly 1920 × 1080. A source that is 1280 × 720 may remain at 1280 × 720, depending on the selected settings.

#### Frame rate

The frame rate should be reviewed against the source and target playback requirements. The 30 FPS example should not be applied automatically if preserving a different source frame rate is more appropriate.

#### Output validation

The existence of an MP4 file is only the first validation step. Basic playback, expected content, duration, and relevant output properties must also be checked before the conversion is considered successful.

---

## 🛠️ Implementation & Evidence Documentation

The video conversion will be performed using HandBrake on the designated workstation. The implementation follows a controlled sequence that begins with application and source-file verification, continues through output configuration and encoding, and ends with inspection of the resulting media file.

The procedure is designed to produce an MP4 file with a documented encoding configuration and to provide sufficient evidence that the conversion was performed and the output was checked.

### Implementation Workflow

The implementation is organized into the following stages:

| **Stage** | **Activity** | **Expected Evidence** |
|:---:|:---:|:---:|
| **1** | Verify HandBrake installation and launch the application | HandBrake interface and application version where available |
| **2** | Load the source video using Open Source, File, or the appropriate source-selection option | Source selection interface and loaded source |
| **3** | Inspect the source video and identify its properties | Source information displayed by HandBrake or the operating system |
| **4** | Configure the output container in the Summary tab | Summary tab showing MP4 |
| **5** | Configure the video encoder and quality settings in the Video tab | Video tab showing H.2654 (x264) and Constant Quality RF 22 |
| **6** | Review resolution and scaling in the Dimensions tab | Dimensions tab showing the configured resolution limit and actual scaled dimensions |
| **7** | Select the output filename and destination | Destination field showing the intended output path | 
| **8** | Start encoding and monitor the process | Start Encode action and encoding status or completion evidence |
| **9** | Locate the resulting output file | Output file visible in the destination directory |
| **10** | Inspect the output properties and perform a playback check | File properties and evidence of successful playback |

The screenshots must be captured from the actual laboratory environment. Where the interface differs between HandBrake versions or operating systems, the documentation should identify the relevant equivalent control instead of implying that every version uses an identical layout.

### Pre-Conversion Checks

Before starting the encoding process, the technician must:

1. Confirm that the correct source video is loaded.
2. Review the available source properties.
3. Confirm that MP4 is selected as the output container.
4. Confirm the intended video encoder and quality settings.
5. Review the resolution, scaling, aspect ratio, and frame rate.
6. Verify that the output destination and filename are correct.
7. Ensure that sufficient free storage space is available at the destination.
8. Preserve the original source file and avoid unintended overwriting of existing files.

Any differences between the planned configuration and the actual HandBrake settings must be recorded.

### Encoding Execution

After completing the pre-conversion checks, the technician selects Start Encode to initiate the transcoding process.

The operation must be allowed to complete before the output is treated as ready for validation. Encoding time varies according to the source video, encoding parameters, encoder preset, and available hardware resources.

If the process fails or does not complete, the technician should review the application status and Activity Log where appropriate, inspect the source and destination paths, and document the corrective action taken.

### Post-Conversion Validation

After encoding, the technician must locate the generated file and verify that it meets the basic requirements of the task.

The validation procedure includes:

1. Confirming that the output file exists at the configured destination.
2. Verifying that the output filename and .mp4 extension are correct.
3. Inspecting the output file size and relevant media properties.
4. Confirming that the video opens in a compatible media player.
5. Checking that the visible content and duration are consistent with the intended source.
6. Recording the final resolution and frame rate where available.
7. Comparing source and output file sizes when both measurements are available.
8. Recording unexpected results, errors, or compatibility limitations.

File size reduction must be reported only if it is supported by the measured source and output sizes. Successful encoding alone does not demonstrate a reduction in file size or establish that the output meets every visual quality requirement.

### Evidence Collection and Documentation Standards

Evidence should be organized in the same sequence as the implementation workflow so that the conversion process can be reviewed and reproduced.

Each screenshot should have a descriptive filename and a short explanation of the technical action or configuration it demonstrates.

The evidence documentation should distinguish between:

* **Planned configuration:** the intended settings established before implementation.
* **Implemented configuration:** the settings actually selected in HandBrake.
* **Observed result:** the properties and status recorded after encoding.
* **Validation result:** the checks performed to determine whether the output meets the requirements.

If a step cannot be completed or a property cannot be verified, the limitation must be recorded explicitly rather than replaced with an assumed result.

The following section documents the practical procedure step by step, with screenshots and observations collected from the laboratory environment.

---

## EV-01 — HandBrake Installation and Application Verification

**Action Performed:** Opened the HandBrake application on the laboratory workstation and verified that the application was available for the video transcoding exercise. The installed version was recorded where available.

**Observed Result:** [Record whether HandBrake launched successfully and document the installed version, if verified.]

**Technical Significance:** This step establishes that the required video transcoding application is available before source selection and encoding configuration begin.

**Evidence Files:**

<img width="858" height="580" alt="01-handbrake-installation" src="https://github.com/user-attachments/assets/e990ba5b-cf9d-489b-87b6-1f89c79aa879" />

---

## EV-02 — Source Video Identification

**Action Performed:** Navigated to the laboratory source directory and identified the original video file before beginning the transcoding process. Opened the file properties to inspect its technical metadata.

**Observed Result:** The source file was identified as `project-video-original.mp4`, an MP4 video file with a displayed size of 245 MB (257,000,000 bytes). The properties window reported a resolution of 1920 × 1080 pixels and a duration of 00:03:45.

**Technical Significance:** Recording the source file's format, size, resolution, and duration establishes a baseline for comparison with the transcoded output. These values help assess whether the conversion preserves the required media characteristics and whether the output file size changes.

**Evidence Files:**

<img width="747" height="440" alt="02-source-video-identification" src="https://github.com/user-attachments/assets/cce00709-20d5-42fd-a82d-d818d85a1e5e" />

---

## EV-03 — Loading the Source Video in HandBrake

**Action Performed:** Opened HandBrake and loaded the source video from the laboratory source directory. Waited for the application to analyze the media and display the available source information and preview.

**Observed Result:** HandBrake displayed the correct source path and video properties, HandBrake correctly analyzed and the settings are validated.

**Technical Significance:** This step confirms that HandBrake can read and analyze the selected media file. Verifying the source before configuring the encoder helps prevent processing the wrong file.

**Evidence Files:**

<img width="858" height="583" alt="03-handbrake-source-loaded" src="https://github.com/user-attachments/assets/fb1b34a5-e806-4cae-a652-ce5ce372bda4" />
