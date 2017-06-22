# 解码帧
给定编解码器上下文和来自媒体流的编码数据包，您可以开始将媒体解码为原始帧。要解码单个帧，您可以使用以下代码：

`//一个编解码器上下文，以及一些来自流/文件的编码数据包。`
`AVCodecContext * codecContext; //请参阅打开编解码器上下文`
`AVPacket *包; //参见阅读媒体话题`


`//将数据包发送到解码器`
`int sendPacketResult = avcodec_send_packet（codecContext，packet）;`
`if（sendPacketResult == AVERROR（EAGAIN））{`
    `//解码器现在无法接收数据包。确保你正在排水。`
`} else if（sendPacketResult <0）{`
    `//无法将数据包发送到解码器`
`}`

`//从解码器获取解码帧`
`AVFrame * frame = av_frame_alloc（）;`
`int decodeFrame = avcodec_receive_frame（codecContext，frame）;`

`if（decodeFrame == AVERROR（EAGAIN））{`
    `//解码器没有足够的数据来产生帧`
    `//除非我们到达流的末尾，否则不会出错`
    `//只传递更多的数据包，直到它足够生成一个帧`
    `av_frame_unref（帧）;`
    `av_freep（帧）;`
`} else if（decodeFrame <0）{`
    `//无法从解码器获取帧`
    `av_frame_unref（帧）;`
    `av_freep（帧）;`
`}`

`//使用框架（即显示它）`
如果要解码所有帧，您可以简单地将以前的代码放在一个循环中，为其连续的数据包提供信息。