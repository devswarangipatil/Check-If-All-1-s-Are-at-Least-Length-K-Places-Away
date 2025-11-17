# Check-If-All-1-s-Are-at-Least-Length-K-Places-Away

Given an binary array nums and an integer k, return true if all 1's are at least k places away from each other, otherwise return false.

 class Solution:
 
    def kLengthApart(self, nums: List[int], k: int) -> bool:
        n, last=len(nums), -(1<<30)
        for i, x in enumerate(nums):
            if x==1:
                if i-last-1<k: return False
                last=i
        return True
        
