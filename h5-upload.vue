<template>
	<view class="page">
		<view class="panel">
			<text class="title">H5 上传 PDF</text>
			<text class="subtitle">在手机浏览器中选择本机 PDF 文件并上传。</text>

			<!-- #ifdef H5 -->
			<label class="file-picker">
				<input class="native-input" type="file" accept="application/pdf,.pdf" multiple @change="onFileChange" />
				<text class="picker-title">选择手机 PDF 文件</text>
				<text class="picker-tip">最多选择 5 个 PDF</text>
			</label>
			<!-- #endif -->

			<!-- #ifndef H5 -->
			<view class="limit-card">
				<text class="limit-title">当前不是 H5 环境</text>
				<text class="limit-text">小程序不能读取手机真实文件路径。请将项目编译为 H5，或把 H5 页面部署为 HTTPS 后通过 web-view 打开。</text>
			</view>
			<!-- #endif -->

			<view v-if="fileList.length" class="file-list">
				<view v-for="(file, index) in fileList" :key="file.id" class="file-item">
					<view class="file-badge">PDF</view>
					<view class="file-info">
						<text class="file-name">{{ file.name }}</text>
						<text class="file-meta">{{ formatSize(file.size) }}{{ file.progress ? ` · ${file.progress}%` : '' }}</text>
						<text class="file-path">{{ file.path }}</text>
					</view>
					<button class="remove-btn" @tap="removeFile(index)">移除</button>
				</view>
			</view>

			<view v-else class="empty-state">
				<text>暂无文件</text>
			</view>

			<button class="upload-btn" :disabled="!fileList.length || uploading" @tap="uploadFiles">
				{{ uploading ? '上传中...' : '上传 PDF' }}
			</button>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				maxFiles: 5,
				uploadServerUrl: '',
				fileList: [],
				uploading: false
			}
		},
		methods: {
			onFileChange(event) {
				// #ifdef H5
				const files = Array.from(event.target.files || [])
				const pdfFiles = files.filter((file) => /\.pdf$/i.test(file.name))

				if (pdfFiles.length !== files.length) {
					uni.showToast({
						title: '仅支持 PDF 文件',
						icon: 'none'
					})
				}

				this.fileList = pdfFiles.slice(0, this.maxFiles).map((file) => ({
					id: `${Date.now()}-${Math.random()}`,
					name: file.name,
					size: file.size,
					path: event.target.value || file.name,
					rawFile: file,
					progress: 0
				}))

				event.target.value = ''
				// #endif
			},
			removeFile(index) {
				this.fileList.splice(index, 1)
			},
			uploadFiles() {
				if (!this.uploadServerUrl) {
					uni.showToast({
						title: '请先配置上传接口',
						icon: 'none'
					})
					return
				}

				this.uploading = true
				this.uploadAllFiles()
					.then(() => {
						this.uploading = false
						uni.showToast({
							title: '上传完成',
							icon: 'success'
						})
					})
					.catch((err) => {
						this.uploading = false
						uni.showToast({
							title: err.message || '上传失败',
							icon: 'none'
						})
					})
			},
			async uploadAllFiles() {
				for (let index = 0; index < this.fileList.length; index += 1) {
					await this.uploadSingleFile(this.fileList[index], index)
				}
			},
			uploadSingleFile(file, index) {
				// #ifdef H5
				return new Promise((resolve, reject) => {
					const formData = new FormData()
					formData.append('file', file.rawFile, file.name)
					formData.append('fileName', file.name)
					formData.append('fileIndex', index)

					const xhr = new XMLHttpRequest()
					xhr.open('POST', this.uploadServerUrl)

					xhr.upload.onprogress = (event) => {
						if (!event.lengthComputable) {
							return
						}

						this.updateFile(index, {
							progress: Math.round((event.loaded / event.total) * 100)
						})
					}

					xhr.onload = () => {
						if (xhr.status < 200 || xhr.status >= 300) {
							reject(new Error('上传接口返回异常'))
							return
						}

						this.updateFile(index, {
							progress: 100
						})
						resolve(xhr.responseText)
					}

					xhr.onerror = () => {
						reject(new Error('上传失败，请检查网络'))
					}

					xhr.send(formData)
				})
				// #endif

				// #ifndef H5
				return Promise.reject(new Error('请在 H5 环境上传'))
				// #endif
			},
			updateFile(index, patch) {
				this.fileList.splice(index, 1, {
					...this.fileList[index],
					...patch
				})
			},
			formatSize(size) {
				if (!size) {
					return '大小未知'
				}

				if (size < 1024 * 1024) {
					return `${(size / 1024).toFixed(1)} KB`
				}

				return `${(size / 1024 / 1024).toFixed(2)} MB`
			}
		}
	}
</script>

<style>
	page {
		background: #f4f6f8;
	}

	.page {
		min-height: 100vh;
		padding: 48rpx 32rpx;
		box-sizing: border-box;
		background: #f4f6f8;
	}

	.panel {
		padding: 32rpx;
		border: 1rpx solid #dce3ea;
		border-radius: 8rpx;
		background: #ffffff;
	}

	.title {
		display: block;
		color: #15202b;
		font-size: 44rpx;
		font-weight: 700;
		line-height: 1.3;
	}

	.subtitle {
		display: block;
		margin-top: 14rpx;
		color: #607080;
		font-size: 28rpx;
		line-height: 1.6;
	}

	.file-picker {
		display: flex;
		min-height: 240rpx;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		margin-top: 32rpx;
		border: 2rpx dashed #7aa7c7;
		border-radius: 8rpx;
		background: #f7fbfd;
	}

	.native-input {
		display: none;
	}

	.picker-title {
		color: #24313d;
		font-size: 32rpx;
		font-weight: 700;
	}

	.picker-tip {
		margin-top: 12rpx;
		color: #607080;
		font-size: 24rpx;
	}

	.limit-card {
		display: flex;
		min-height: 200rpx;
		flex-direction: column;
		justify-content: center;
		margin-top: 32rpx;
		padding: 28rpx;
		border-radius: 8rpx;
		background: #f4f7f9;
	}

	.limit-title {
		color: #24313d;
		font-size: 30rpx;
		font-weight: 700;
	}

	.limit-text {
		margin-top: 12rpx;
		color: #607080;
		font-size: 26rpx;
		line-height: 1.6;
	}

	.file-list {
		display: flex;
		flex-direction: column;
		gap: 20rpx;
		margin-top: 28rpx;
	}

	.file-item {
		display: flex;
		align-items: center;
		gap: 20rpx;
		padding: 20rpx;
		border: 1rpx solid #e2e8ee;
		border-radius: 8rpx;
		background: #ffffff;
	}

	.file-badge {
		display: flex;
		width: 72rpx;
		height: 72rpx;
		flex-shrink: 0;
		align-items: center;
		justify-content: center;
		border-radius: 8rpx;
		background: #d83b3b;
		color: #ffffff;
		font-size: 22rpx;
		font-weight: 700;
	}

	.file-info {
		display: flex;
		min-width: 0;
		flex: 1;
		flex-direction: column;
		gap: 8rpx;
	}

	.file-name {
		overflow: hidden;
		color: #24313d;
		font-size: 28rpx;
		font-weight: 600;
		text-overflow: ellipsis;
		white-space: nowrap;
	}

	.file-meta,
	.file-path {
		overflow: hidden;
		color: #758494;
		font-size: 24rpx;
		text-overflow: ellipsis;
		white-space: nowrap;
	}

	.file-path {
		color: #9aa6b2;
		font-size: 20rpx;
	}

	.remove-btn {
		width: 112rpx;
		height: 60rpx;
		margin: 0;
		padding: 0;
		border: 1rpx solid #d8e0e7;
		border-radius: 8rpx;
		background: #ffffff;
		color: #52606d;
		font-size: 24rpx;
		line-height: 60rpx;
	}

	.empty-state {
		display: flex;
		align-items: center;
		justify-content: center;
		min-height: 120rpx;
		color: #758494;
		font-size: 26rpx;
	}

	.upload-btn {
		width: 100%;
		height: 88rpx;
		margin-top: 32rpx;
		border-radius: 8rpx;
		background: #1f7a62;
		color: #ffffff;
		font-size: 30rpx;
		font-weight: 700;
		line-height: 88rpx;
	}

	.remove-btn::after,
	.upload-btn::after {
		border: none;
	}

	.upload-btn[disabled] {
		background: #b9c8c3;
		color: #ffffff;
	}
</style>
