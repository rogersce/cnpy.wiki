#include <iostream>
#include <vector>
#include "cnpy.h"

#include <opencv2/core/core.hpp>
#include <opencv2/highgui/highgui.hpp>

using namespace std;

int main()
{
  cv::Mat im = cv::imread( "image.png" );
  cv::imshow( "win", im );
  cv::waitKey(0);

  unsigned int shape[] = {0,0,0};
  shape[0] = im.rows;
  shape[1] = im.cols;
  shape[2] = (unsigned int)im.channels();
  cnpy::npy_save("arr1.npy",im.data,(const unsigned int*)shape,3,"w");


}
