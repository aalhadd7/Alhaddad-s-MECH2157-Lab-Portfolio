
# RC 2 Sliding Fit Design and Verification

## Project Overview

The objective of this project was to design and manufacture a functional two-part assembly that demonstrates an RC 2 sliding fit using SLA 3D printing. I designed a small storage box with a removable sliding lid that can be used to store screws, nuts, washers, and other small components. The design allows the lid to slide along two internal grooves while maintaining alignment and minimizing unwanted movement.

## 1. Research and Planning

### RC 2 Sliding Fit

According to the Machinery's Handbook and ANSI B4.1, an RC 2 sliding fit is intended for applications requiring accurate positioning while allowing components to move smoothly with minimal clearance.

Common applications include:

- Sliding covers and lids
- Precision alignment components
- Manufacturing jigs and fixtures
- Adjustable mechanical components
- Low-speed sliding mechanisms

### Nominal Size and Clearance

For this project, I selected a nominal sliding interface width of approximately 25 mm. The RC 2 clearance requirements for this nominal size are shown below.

| Parameter | Value |
|---|---:|
| Nominal size | 25 mm |
| Minimum RC 2 clearance | 0.00762 mm |
| Maximum RC 2 clearance | 0.03048 mm |
| Target midpoint clearance | 0.01905 mm |

The clearance is calculated using:

**Clearance = Internal Feature Width - External Feature Width**

Although RC 2 specifications are primarily associated with cylindrical components, the same clearance concept was applied to the rectangular sliding interface of the box and lid.

### Resin Shrinkage and Dimensional Accuracy

SLA resin can experience dimensional changes during printing and post-curing. These changes can affect the accuracy of the sliding surfaces and cause the fit to become too tight or too loose. Additional clearance was incorporated into the groove geometry to account for potential manufacturing variation. However, the final clearance must be measured after printing and curing to determine whether it satisfies the RC 2 requirements.

### Initial Hand Sketch

The initial design consisted of a rectangular storage box with a removable lid and internal grooves that guide the lid during opening and closing.


<img width="308" height="354" alt="Screenshot 2026-12-03 at 1 34 42 PM" src="https://github.com/user-attachments/assets/a5b03b9f-47a9-434d-9d15-0ce95b36f66b" />


### Real-World Application

A sliding-lid storage box provides a practical way to organize small hardware and mechanical components. A controlled sliding fit keeps the lid aligned with the box while allowing it to be removed without excessive force or unwanted movement.

## 2. CAD Design

Both components were designed in SOLIDWORKS. The assembly consists of two separate parts:

- Part A: Storage box with internal sliding grooves
- Part B: Removable sliding lid

### Part A: Storage Box

The box was created using a rectangular sketch followed by a boss extrusion. A shell feature was then applied to create the internal storage compartment while maintaining a consistent wall thickness.

| Design Feature | Dimension |
|---|---:|
| Box length | 40 mm |
| Box width | 25 mm |
| Box height | 15 mm |
| Wall thickness | 2 mm |
| Initial opening width | 21 mm |
| Initial opening height | 4 mm |
| Groove width | 23.01 mm |
| Groove height | 2 mm |
| Groove cut depth | 38 mm |



<img width="854" height="377" alt="Screenshot 2026-12-03 at 1 19 34 PM" src="https://github.com/user-attachments/assets/7b486110-b6bb-415e-98c1-f2519a3ffc24" />


<img width="823" height="356" alt="Screenshot 2026-12-03 at 1 19 44 PM" src="https://github.com/user-attachments/assets/8692135c-09e3-4699-9a12-fdab0b071b7a" />


<img width="931" height="424" alt="Screenshot 2026-12-03 at 1 19 52 PM" src="https://github.com/user-attachments/assets/8c22756b-50d9-4afb-99ff-d9059bd97b45" />



<img width="872" height="408" alt="Screenshot 2026-12-03 at 1 20 01 PM" src="https://github.com/user-attachments/assets/a6bebf55-f5d5-4c3c-ba9b-d08a41ea8d7f" />

<img width="940" height="448" alt="Screenshot 2026-12-03 at 1 20 09 PM" src="https://github.com/user-attachments/assets/4393f9a1-0d05-4902-80ba-ba0b90e8b214" />




### Part B: Sliding Lid

The lid was designed using a rectangular sketch and a thin boss extrusion. A small rectangular tab was added to provide a gripping surface when opening and closing the box.

| Design Feature | Dimension |
|---|---:|
| Lid length | 35 mm |
| Lid width shown in initial CAD | 25 mm |
| Lid thickness | 1.5 mm |
| Handle width | 6 mm |
| Handle extension | 8 mm |

The handle allows the user to operate the lid without requiring any additional components.

<img width="880" height="414" alt="Screenshot 2026-12-03 at 1 18 44 PM" src="https://github.com/user-attachments/assets/86e29969-89f0-4dff-84a4-fa327931ac30" />

<img width="862" height="417" alt="Screenshot 2026-12-03 at 1 18 53 PM" src="https://github.com/user-attachments/assets/acd360a9-e50c-4e54-8f6b-b826db91eafa" />

<img width="876" height="380" alt="Screenshot 2026-12-03 at 1 19 00 PM" src="https://github.com/user-attachments/assets/ffa24899-dd4e-46c9-804c-d162e583848e" />


<img width="897" height="436" alt="Screenshot 2026-12-03 at 1 19 09 PM" src="https://github.com/user-attachments/assets/0ed2465c-a816-4f8d-a6e2-35e96efc07d6" />



### Design Modification

During the design process, I decided to change the opening and closing mechanism from the front of the box to the top. The original design used a front-opening mechanism. I relocated the opening mechanism to the top to make the box easier to access and operate. This modification also provides better access to the contents without requiring the box to be tilted or repositioned. The updated design maintains the sliding-fit concept while improving the functionality of the storage box.


### Clearance and Tolerance Considerations

The internal groove width and the corresponding lid width are the critical dimensions controlling the lateral sliding fit. The groove height is 2 mm, while the lid thickness is 1.5 mm, providing a vertical clearance of:

**Vertical Clearance = 2.00 - 1.50 = 0.50 mm**

This additional vertical clearance accommodates potential printing variation and reduces the possibility of the lid binding during operation. The lateral clearance is the primary dimension used to evaluate the intended RC 2 sliding fit. The final mating dimensions must be checked against the RC 2 tolerance range and verified using physical measurements.


## 3. Preprocessing for 3D Printing

### Printer and Material Selection

The two components were prepared for SLA printing using PreForm. Clear V5 resin was selected for its surface finish and suitability for producing detailed components.

| Printing Parameter | Setting |
|---|---|
| Printer | Formlabs Form 4 |
| Machine name | HiddenCod |
| Printing technology | SLA |
| Slicing software | PreForm |
| Material | Grey V5 Resin |
| Layer height | 0.050 mm |
| Print settings | Default |
| Estimated print time | 2 hours |
| Number of layers | 900 |
| Support touchpoints | 129 |
| Box wall thickness | 2 mm |
| Lid thickness | 1.5 mm |

### Build Orientation and Supports

Both components were positioned at an angle on the build plate rather than directly against the printing surface.
This orientation was selected to reduce large cross-sectional areas during printing and help maintain dimensional accuracy. Supports were placed beneath the components to stabilize the geometry throughout the printing process.
The box and lid were positioned together on the same build plate. Care must be taken when removing supports near the sliding surfaces because remaining support marks could interfere with the fit.


<img width="604" height="362" alt="Screenshot 2026-12-03 at 1 41 25 PM" src="https://github.com/user-attachments/assets/e22f2372-ca4d-463f-b295-ba080f4e3a29" />

### Material Volume

| Component | Resin Volume |
|---|---:|
| Printed models | 6.69 mL |
| Supports | 1.86 mL |
| Rafts | 4.18 mL |
| Total reported volume | 12.72 mL |
| Maximum allowable volume | 20.00 mL |
| Remaining allowable volume | 7.28 mL |

The total resin volume, including supports and rafts, was 12.72 mL, which satisfies the assignment's maximum volume requirement of 20 mL.

The design uses approximately 63.6% of the permitted resin volume.

### Print Validation

PreForm successfully validated the print setup for:

- Unsupported models
- Minima
- Cups

The print job was successfully uploaded to the printer.

<img width="627" height="468" alt="Screenshot 2026-12-03 at 1 42 24 PM" src="https://github.com/user-attachments/assets/9de9a33e-c42c-44d7-9c11-a9b88dec729c" />

## 4. Post-Processing

After SLA printing, the components require washing, curing, and support removal before the final fit can be evaluated.

### Washing

The washing process removes excess uncured resin from the components, particularly inside the box and along the internal sliding grooves.


### Curing

UV curing is used to develop the final material properties of the printed components. Dimensional changes during curing must be considered when evaluating the sliding fit.


### Support Removal

The supports must be removed carefully to prevent damage to the lid, box walls, and critical sliding surfaces. Any remaining support marks that interfere with the sliding motion should be removed carefully.


### Surface Finish and Dimensional Accuracy

The following characteristics are evaluated after post-processing:

- Surface smoothness
- Remaining support marks
- Deformation or warping
- Dimensional changes after curing
- Condition of the sliding grooves

## 5. Fit Test

### Dimensional Measurements

Digital calipers are used to measure the internal groove width and the corresponding external lid width after printing and post-processing.

These measurements are necessary to determine the actual clearance between the two components.

| Feature | CAD Dimension | Measured Dimension | Deviation |
|---|---:|---:|---:|
| Groove width | 23.01 mm | 22.97 | 0.4 |
| Groove height | 2.00 mm | 1.96 | 0.4 |
| Lid thickness | 1.50 mm | 1.48 | 0.2 |

### Functional Testing

The functional test evaluates whether the lid can slide into and out of the box while remaining accurately positioned within the grooves.

The following criteria are used to evaluate the assembly:

- Smooth opening and closing
- Minimal unwanted lateral movement
- Proper alignment between components
- No excessive force required during operation
- No binding along the sliding surfaces

<img width="455" height="319" alt="Screenshot 2026-12-03 at 1 39 57 PM" src="https://github.com/user-attachments/assets/4ebc550a-c79d-4e7d-8ac1-942513d90497" />


<img width="245" height="139" alt="Screenshot 2026-12-03 at 1 40 08 PM" src="https://github.com/user-attachments/assets/90ad8141-f712-47c3-b6d4-76640bf5353c" />



## 6. Lessons Learned

### Design Challenges

The main challenge in this project was balancing the small clearance required by an RC 2 sliding fit with the dimensional limitations of SLA printing. A clearance that is too small can prevent the lid from sliding, while excessive clearance can result in unwanted movement and poor alignment. Changing the opening mechanism from the front to the top also demonstrated the importance of considering usability during the design process rather than focusing only on the mechanical fit.

### Manufacturing Considerations

Resin shrinkage, curing, support placement, surface roughness, and printer calibration can all affect the final dimensions of SLA-printed components. Even small dimensional changes can significantly affect a precision sliding fit. This makes physical measurements and functional testing important parts of the design verification process.

### Future Improvements

If I were to repeat this project, I would:

- Print small clearance test samples before manufacturing the final assembly.
- Adjust the groove dimensions based on measured resin shrinkage.
- Improve support placement to minimize marks on the sliding surfaces.
- Add small chamfers to the leading edges of the lid to make insertion easier.
- Measure the components before and after curing to evaluate dimensional changes.
- Use more precise measuring equipment to verify the small RC 2 clearance range.

### Time and Resources

| Activity | Time Spent |
|---|---|
| Research and planning | 30 Minutes |
| CAD modeling | 2 Hours |
| Preprocessing | 1 Hour |
| SLA printing | Approximately 2 hours (estimated) |
| Post-processing | 1 Hour |
| Fit testing and documentation | 4 Hours |
| Total time | 9 Hours and 30 Minutes |

### Resources Used

- Machinery's Handbook, ANSI B4.1, Running and Sliding Fits, Table 8a
- SOLIDWORKS
- Formlabs PreForm
- Formlabs Form 4 SLA Printer
- Clear V5 Resin
- Digital Calipers
- Formlabs Form 4 Design Guide

## Conclusion

This project demonstrates the application of a precision sliding-fit concept in a functional storage box. The two-part design uses internal grooves and a removable lid to provide controlled sliding motion. The design was modified from a front-opening mechanism to a top-opening mechanism to improve accessibility and usability. The total estimated resin consumption was 12.72 mL, meeting the maximum material requirement. Final dimensional measurements and functional testing are required to determine whether the manufactured assembly achieves the intended RC 2 sliding fit.

## References

- [Machinery's Handbook, 31st Edition - Running and Sliding Fits](https://online.flippingbook.com/view/954192180/718-719/)
- [Formlabs Form 4 Design Guide](https://formlabs.com/white-papers/form-4-design-guide/)
- [Formlabs Clear V5 Resin](https://formlabs.com/products/clear-resin/)

