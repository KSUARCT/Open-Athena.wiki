tl;dr everything (I think) that needs to be done to get this working, created by reverse engineering the OpenAthena android app.

I need:


x is pixel selection on X axis

y is pixel selection on Y axis

focal Length over X in pixels for alphax (calc is focalLength/mmWidthperPixel)

focal Length over Y in pixels for alphay (calc is alphaX / pixelAspectRatio)

scale Ratio for crops

not sure if the following code is useful, but leaving it here for now:
intrinsic Matrix is:

 double[] intrinsicMatrix = new double[9];

        intrinsicMatrix[0] = alpha_x;

        intrinsicMatrix[1] = 0.0d; // gamma, the skew coefficient between the x and the y axis, and is often 0.

        intrinsicMatrix[2] = imageWidth / 2.0d; // cx

        intrinsicMatrix[3] = 0.0d;

        intrinsicMatrix[4] = alpha_y;

        intrinsicMatrix[5] = imageHeight / 2.0d; // cy

        intrinsicMatrix[6] = 0.0d;

        intrinsicMatrix[7] = 0.0d;

        intrinsicMatrix[8] = 1.0d;

(not sure if the intrisicMatrix is used anywhere else, leaving it here for now)

fx = alpha_x

fy = alpha_y

cx = imageWidth/2.0

cy = imageHeight/2.0

xDistorted = x - cx

yDisorted = y - cy

yNormalized = (yDistorted)/fy

xNormalized = (xDisorted)/fx

x and y undisorted = x and y disorted




R1, R2, T1, and T2 are radial distortion and tangential distortion.\
for the OAK-D Pro: (insert numbers here when I have them)





public double[] correctDistortion(double xNormalized, double yNormalized) {
        double x = xNormalized;
        double y = yNormalized;
        double r2 = x*x + y*y;
        double r4 = r2 * r2;

        // Radial distortion correction
        double xCorrectedNormalized = x * (1 + k1 * r2 + k2 * r4);
        double yCorrectedNormalized = y * (1 + k1 * r2 + k2 * r4);

        // Tangential distortion correction
        xCorrectedNormalized = xCorrectedNormalized + (2 * p1 * x * y + p2 * (r2 + 2 * x * x));
        yCorrectedNormalized = yCorrectedNormalized + (p1 * (r2 + 2 * y * y) + 2 * p2 * x * y);

        return new double[] {xCorrectedNormalized, yCorrectedNormalized}; 
xCorrectedNormalized will become xUndisorted * fx, yCorrectedNormalized will become yUndisorted * fy

 // calculate ray angles using undistorted coordinates
        double azimuth = Math.atan2(xUndistorted, fx);
        double elevation = Math.atan2(yUndistorted, fy);

        azimuth = Math.toDegrees(azimuth); (the things we want)
        elevation = Math.toDegrees(elevation); (the things we want)



